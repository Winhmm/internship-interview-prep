# Bài 9: Tập hợp (Set)

> **Java Core · Collections · Bài 9/17**
>
> `Set` là bản hợp đồng của mọi tập hợp **không có phần tử trùng**. Bài này học những gì **mọi** loại `Set` đều làm được: thêm mà không sợ trùng, kiểm tra có hay không, và các phép toán giữa hai nhóm như phần chung, phần riêng. Ba bài tiếp theo sẽ mở nắp từng lớp: `HashSet`, `LinkedHashSet` và `TreeSet`.

**Sau bài này bạn sẽ nắm được:**

- [x] `Set` hứa điều gì, và cố tình **không** hứa điều gì
- [x] Dùng giá trị trả về của `add` để phát hiện trùng
- [x] Phân biệt ba lớp `HashSet`, `LinkedHashSet`, `TreeSet` qua thứ tự
- [x] Bốn phép toán: hợp, giao, hiệu, hiệu đối xứng
- [x] "Trùng" được quyết định bằng cách nào ở từng lớp
- [x] Hai điều bất ngờ của `Set.of`
- [x] Bốn bài toán kinh điển dùng "sổ ghi những gì đã gặp"

**Bản đồ bài học:**

```mermaid
mindmap
  root((Set))
    Lời hứa
      Không trùng
      Kiểm tra nhanh
      Không có chỉ số
    Ba lớp
      HashSet
      LinkedHashSet
      TreeSet
    Phép toán
      Hợp
      Giao
      Hiệu
      Tập con
    Thế nào là trùng
      equals và hashCode
      compareTo
    Không sửa được
      Set.of
      Set.copyOf
    Bài toán
      Đã gặp chưa
      Hai số có tổng
      Dãy liên tiếp
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ câu hỏi của `Set`: **"có hay chưa?"**. Câu hỏi "thứ mấy?" là của `List`.
> 2. Khi dạy phép toán tập hợp, vẽ hai vòng tròn dưới sàn. Ai thích trà sữa đứng vòng bên trái, ai thích cà phê đứng vòng bên phải, thích cả hai thì đứng chỗ giao nhau. Lớp tự thấy hợp, giao, hiệu là gì.
> 3. Các bài toán ở [mục 9](#9-bốn-bài-toán-kinh-điển) đều dùng chung một ý: **vừa đi vừa ghi sổ những gì đã gặp**.

> [!NOTE]
> **Kiến thức cần có trước:** [Tổng quan Collections](./01-overview.md) và [equals, hashCode](./08-equals-and-hash-code.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Set là gì?](#1-set-là-gì)
2. [Các thao tác](#2-các-thao-tác)
3. [Ba lớp, ba thứ tự](#3-ba-lớp-ba-thứ-tự)
4. [Phép toán giữa hai tập hợp](#4-phép-toán-giữa-hai-tập-hợp)
5. [Thế nào là trùng?](#5-thế-nào-là-trùng)
6. [Set không sửa được](#6-set-không-sửa-được)
7. [So sánh hai Set](#7-so-sánh-hai-set)
8. [List hay Set?](#8-list-hay-set)
9. [Bốn bài toán kinh điển](#9-bốn-bài-toán-kinh-điển)
10. [EnumSet và Set cho nhiều luồng](#10-enumset-và-set-cho-nhiều-luồng)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Ví dụ tổng hợp: trao đổi hình dán](#12-ví-dụ-tổng-hợp-trao-đổi-hình-dán)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn đang sưu tầm hình dán để lấp đầy một cuốn album 50 ô. Mỗi ô chỉ dán được **một** tấm. Mua gói mới, mở ra thấy tấm số 7, mà ô số 7 đã có rồi. Bạn không dán đè lên, bạn để tấm đó sang một bên: **trùng**.

Bạn cùng lớp cũng sưu tầm. Hai đứa ngồi xuống so album và hỏi nhau:

- *"Cả hai đứa đều có tấm nào?"*
- *"Bạn có tấm nào mà mình chưa có?"*
- *"Gộp lại thì hai đứa có được bao nhiêu tấm khác nhau?"*

Cuốn album là `Set`: mỗi thứ chỉ có một, và câu hỏi quan trọng nhất là *"có tấm này chưa?"*. Ba câu hỏi khi trao đổi chính là ba **phép toán tập hợp**: giao, hiệu và hợp.

![Cuốn album: tấm đã có thì không dán thêm được, và so album với bạn để biết tấm chung, tấm thiếu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/09-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Tập hợp (set)** | Nhóm không có phần tử trùng | Cuốn album hình dán |
| **Hợp (union)** | Mọi thứ có ở ít nhất một bên | Gộp hai album |
| **Giao (intersection)** | Những thứ có ở cả hai bên | Tấm mà cả hai cùng có |
| **Hiệu (difference)** | Có ở bên này, không có ở bên kia | Tấm bạn có mà mình thiếu |
| **Hiệu đối xứng** | Có ở đúng một bên | Những tấm đáng để trao đổi |
| **Tập con (subset)** | Mọi phần tử đều nằm trong tập kia | Album của em nằm gọn trong album của mình |
| **Rời nhau (disjoint)** | Không có phần tử chung nào | Hai đứa không trùng tấm nào |
| **Sổ đã gặp (seen set)** | `Set` ghi lại những gì đã đi qua | Đánh dấu tên trong danh sách điểm danh |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 8 | Dùng được `Set` và các phép toán tập hợp |
| **Lần hai** | 5, 6, 7, 9.1 đến 9.3, 12 | Hiểu thế nào là trùng, giải được bài toán cơ bản |
| **Khi ôn phỏng vấn** | 9.4, 10, 11 | Bài khó, `EnumSet` và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Set là gì?

### 1.1. Điều được hứa và điều không được hứa

`Set` là interface kế thừa `Collection`:

| | `Set` | `List` |
| :--- | :---: | :---: |
| Không có phần tử trùng | **Hứa** | Không |
| Giữ thứ tự thêm vào | Không hứa, tùy lớp | Hứa |
| Lấy theo chỉ số `get(i)` | **Không có** | Có |
| Nhiều nhất một `null` | Tùy lớp | Bao nhiêu cũng được |

### 1.2. Set không thêm phương thức mới nào quan trọng

Mở tài liệu ra bạn sẽ ngạc nhiên: `Set` có gần như **đúng những phương thức của `Collection`**. Nó không thêm *việc làm được*, nó thêm *quy định*:

- `add(x)` phải **từ chối** khi đã có phần tử bằng `x`.
- Hai `Set` bằng nhau khi có cùng phần tử, **không kể thứ tự**.

Đây là ví dụ hay cho thấy interface không chỉ là danh sách phương thức, mà là **lời cam kết về cách hoạt động**.

### 1.3. Ai cài đặt Set?

`Set` là interface nên không `new Set<>()` được. Ba lớp chính:

| Lớp | Thứ tự khi duyệt | Học ở |
| :--- | :--- | :--- |
| `HashSet` | Không đoán trước được | [Bài 10](./10-hash-set.md) |
| `LinkedHashSet` | Theo lúc thêm vào | [Bài 11](./11-linked-hash-set.md) |
| `TreeSet` | Tăng dần | [Bài 12](./12-tree-set.md) |

---

## 2. Các thao tác

### 2.1. Thêm, kiểm tra, xóa

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<Integer> album = new HashSet<>();
        System.out.println(album.add(7));         // dán được
        System.out.println(album.add(12));
        System.out.println(album.add(7));         // đã có, không dán
        System.out.println("size " + album.size());

        System.out.println(album.contains(12));
        System.out.println(album.remove(12));     // có thì xóa, trả về true
        System.out.println(album.remove(99));     // không có thì thôi, không báo lỗi
        System.out.println(album);
    }
}
```

**Kết quả:**

```text
true
true
false
size 2
true
true
false
[7]
```

![add trả về true khi phần tử mới, false khi đã có](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/09-add.png)

`add` trả về **`true` nếu tập hợp thay đổi**. Chỉ một dòng `if (!set.add(x))` là phát hiện được phần tử trùng, không cần gọi `contains` trước.

> [!NOTE]
> Khi thêm phần tử trùng, `Set` **giữ cái cũ**, bỏ cái mới. Với `Integer` thì không khác gì. Với đối tượng chỉ so theo mã, điều này có nghĩa là thông tin mới bị bỏ qua.

### 2.2. Lấy phần tử ra khỏi Set

Không có `get(i)`, vậy lấy phần tử bằng cách nào?

```java
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<String> names = new LinkedHashSet<>(List.of("An", "Binh", "Chi"));

        for (String n : names) {                          // cách thường dùng nhất: duyệt
            System.out.print(n + " ");
        }
        System.out.println();

        String any = names.iterator().next();             // lấy một phần tử nào đó
        System.out.println(any);

        String withB = names.stream()                     // tìm theo điều kiện
                .filter(n -> n.startsWith("B"))
                .findFirst()
                .orElse("none");
        System.out.println(withB);

        List<String> asList = List.copyOf(names);         // cần chỉ số thì chép sang List
        System.out.println(asList.get(2));
    }
}
```

**Kết quả:**

```text
An Binh Chi 
An
Binh
Chi
```

Nếu bạn thường xuyên cần "lấy đối tượng có mã X", thì thứ bạn cần là **`Map`**, không phải `Set`. `Set` chỉ trả lời có hay không.

---

## 3. Ba lớp, ba thứ tự

```java
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        List<String> added = List.of("mango", "apple", "kiwi", "banana", "apple");
        System.out.println("added:         " + added);
        System.out.println("HashSet:       " + new HashSet<>(added));
        System.out.println("LinkedHashSet: " + new LinkedHashSet<>(added));
        System.out.println("TreeSet:       " + new TreeSet<>(added));
    }
}
```

**Kết quả:**

```text
added:         [mango, apple, kiwi, banana, apple]
HashSet:       [banana, apple, kiwi, mango]
LinkedHashSet: [mango, apple, kiwi, banana]
TreeSet:       [apple, banana, kiwi, mango]
```

![Cùng năm món thêm vào: HashSet lộn xộn, LinkedHashSet đúng thứ tự thêm, TreeSet theo chữ cái](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/09-three-orders.png)

Cả ba đều bỏ `apple` thứ hai. Khác nhau ở thứ tự, và cái giá phải trả:

| | `HashSet` | `LinkedHashSet` | `TreeSet` |
| :--- | :---: | :---: | :---: |
| Thứ tự | Không | Lúc thêm vào | Tăng dần |
| `add`, `contains`, `remove` | `O(1)` | `O(1)` | `O(log n)` |
| Phần tử cần có | `equals`, `hashCode` | `equals`, `hashCode` | `Comparable` hoặc `Comparator` |
| `null` | Được một | Được một | Không |
| Khả năng riêng | Nhanh nhất | Nhớ thứ tự | Tìm gần nhất, lấy khoảng |

**Mặc định chọn `HashSet`.** Cần giữ thứ tự thêm thì `LinkedHashSet`. Cần sắp xếp thì `TreeSet`.

---

## 4. Phép toán giữa hai tập hợp

### 4.1. Bốn phép toán

```java
import java.util.Set;
import java.util.TreeSet;

public class Main {
    static <T> Set<T> union(Set<T> a, Set<T> b) {
        Set<T> r = new TreeSet<>(a);            // luôn chép ra trước, giữ nguyên a
        r.addAll(b);
        return r;
    }

    static <T> Set<T> intersection(Set<T> a, Set<T> b) {
        Set<T> r = new TreeSet<>(a);
        r.retainAll(b);                         // chỉ giữ lại phần tử có trong b
        return r;
    }

    static <T> Set<T> difference(Set<T> a, Set<T> b) {
        Set<T> r = new TreeSet<>(a);
        r.removeAll(b);                         // bỏ đi phần tử có trong b
        return r;
    }

    public static void main(String[] args) {
        Set<Integer> mine = Set.of(1, 2, 3, 5, 8);
        Set<Integer> yours = Set.of(2, 3, 4, 8, 9);

        System.out.println("union:        " + union(mine, yours));
        System.out.println("both have:    " + intersection(mine, yours));
        System.out.println("only mine:    " + difference(mine, yours));
        System.out.println("only yours:   " + difference(yours, mine));
        System.out.println("worth trading " + difference(union(mine, yours), intersection(mine, yours)));
    }
}
```

**Kết quả:**

```text
union:        [1, 2, 3, 4, 5, 8, 9]
both have:    [2, 3, 8]
only mine:    [1, 5]
only yours:   [4, 9]
worth trading [1, 4, 5, 9]
```

![Bốn hình tròn giao nhau: hợp tô cả hai, giao tô phần chung, hiệu tô một bên, hiệu đối xứng tô hai phần riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/09-operations.png)

| Phép toán | Phương thức | Đổi chỗ hai bên có khác không |
| :--- | :--- | :---: |
| Hợp | `addAll` | Không |
| Giao | `retainAll` | Không |
| Hiệu | `removeAll` | **Có** |
| Hiệu đối xứng | Hợp trừ giao | Không |

> [!WARNING]
> `addAll`, `retainAll`, `removeAll` **sửa thẳng** tập hợp đang gọi. Quên chép ra trước là mất dữ liệu gốc.

### 4.2. Tập con và rời nhau

```java
import java.util.Collections;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<String> required = Set.of("java", "sql");
        Set<String> an = Set.of("java", "sql", "git");
        Set<String> binh = Set.of("java", "python");

        System.out.println("An qualifies:   " + an.containsAll(required));
        System.out.println("Binh qualifies: " + binh.containsAll(required));

        Set<String> allergies = Set.of("milk", "peanut");
        Set<String> cake = Set.of("flour", "egg", "milk");
        System.out.println("Cake is safe:   " + Collections.disjoint(allergies, cake));
    }
}
```

**Kết quả:**

```text
An qualifies:   true
Binh qualifies: false
Cake is safe:   false
```

- `a.containsAll(b)`: `b` có phải là **tập con** của `a` không? Dùng để kiểm tra đủ điều kiện, đủ quyền.
- `Collections.disjoint(a, b)`: hai bên có **không chung gì** không? Dùng để kiểm tra xung đột.

---

## 5. Thế nào là trùng?

Câu trả lời khác nhau tùy lớp:

| Lớp | Coi là trùng khi |
| :--- | :--- |
| `HashSet`, `LinkedHashSet` | Cùng `hashCode` **và** `equals` trả về `true` |
| `TreeSet` | `compareTo` hoặc `Comparator` trả về **0** |

```java
import java.util.HashSet;
import java.util.List;
import java.util.Set;
import java.util.TreeSet;

record Fruit(String name, int price) { }

public class Main {
    public static void main(String[] args) {
        List<String> words = List.of("Tea", "tea", "TEA");
        System.out.println(new HashSet<>(words).size());

        Set<String> ignoreCase = new TreeSet<>(String.CASE_INSENSITIVE_ORDER);
        ignoreCase.addAll(words);
        System.out.println(ignoreCase);

        Set<Fruit> fruits = new HashSet<>();
        fruits.add(new Fruit("kiwi", 10));
        fruits.add(new Fruit("kiwi", 10));      // record: cùng nội dung là bằng nhau
        fruits.add(new Fruit("kiwi", 12));      // khác giá: phần tử khác
        System.out.println(fruits.size());
    }
}
```

**Kết quả:**

```text
3
[Tea]
2
```

![HashSet hỏi equals nên Tea khác tea, TreeSet không phân biệt hoa thường thì coi cả ba là một](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/09-what-is-duplicate.png)

Lớp bạn tự viết mà chưa có `equals` và `hashCode` thì `HashSet` **không loại được phần tử trùng**. Lý do có đầy đủ ở [bài 8, mục 4.4](./08-equals-and-hash-code.md#44-quên-hashcode-thì-sao). Còn với `TreeSet`, hai phần tử khác nhau mà so sánh ra 0 thì một cái sẽ **biến mất**, xem [bài 12](./12-tree-set.md#3-trùng-nghĩa-là-so-sánh-ra-0).

---

## 6. Set không sửa được

```java
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<String> days = Set.of("Sat", "Sun");
        try {
            days.add("Mon");
        } catch (UnsupportedOperationException e) {
            System.out.println("cannot modify");
        }

        try {
            Set.of("a", "b", "a");
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }

        System.out.println(Set.copyOf(List.of("a", "b", "a")).size());   // copyOf thì tự bỏ trùng
    }
}
```

**Kết quả:**

```text
cannot modify
duplicate element: a
2
```

**Hai điều bất ngờ của `Set.of`:**

1. **Truyền trùng thì ném lỗi**, không âm thầm bỏ qua. Lý do: bạn đang viết tay danh sách này, viết trùng gần như chắc chắn là nhầm. `Set.copyOf` nhận dữ liệu có sẵn nên tự bỏ trùng.
2. **Thứ tự thay đổi mỗi lần chạy chương trình.** Java cố ý trộn ngẫu nhiên để không ai viết code dựa vào thứ tự đó. Hãy tự thử: in `Set.of("a", "b", "c", "d")` rồi chạy lại vài lần.

> [!TIP]
> Cần tập hợp cố định mà vẫn đúng thứ tự: `Collections.unmodifiableSet(new LinkedHashSet<>(List.of(...)))`.

---

## 7. So sánh hai Set

```java
import java.util.HashSet;
import java.util.List;
import java.util.Set;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        Set<Integer> a = new HashSet<>(List.of(1, 2, 3));
        Set<Integer> b = new TreeSet<>(List.of(3, 2, 1));
        System.out.println(a.equals(b));
        System.out.println(a.hashCode() == b.hashCode());
        System.out.println(a.equals(List.of(1, 2, 3)));

        Set<Set<Integer>> groups = new HashSet<>();      // tập hợp của các tập hợp
        groups.add(Set.of(1, 2));
        groups.add(Set.of(2, 1));
        System.out.println(groups.size());
    }
}
```

**Kết quả:**

```text
true
true
false
1
```

Hai `Set` bằng nhau khi **cùng số phần tử và cùng nội dung**, không kể thứ tự, không kể lớp. `hashCode` của `Set` là **tổng** mã băm các phần tử, nhờ vậy đổi thứ tự vẫn ra một số.

Điều này mở ra cách làm rất gọn: muốn biết hai nhóm có cùng thành viên không, chỉ cần so hai `Set`.

---

## 8. List hay Set?

| Câu hỏi | Nếu có thì chọn |
| :--- | :--- |
| Một thứ xuất hiện hai lần có ý nghĩa không? | `List` |
| Cần biết phần tử thứ mấy? | `List` |
| Cấm trùng? | `Set` |
| Hỏi "có chứa không" rất nhiều lần? | `Set` |
| Cần phần chung, phần riêng của hai nhóm? | `Set` |

![List hỏi phần tử thứ mấy, Set hỏi có hay chưa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/09-list-or-set.png)

**Đổi qua lại:**

```java
import java.util.ArrayList;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        List<String> list = List.of("tea", "milk", "tea", "bread");
        Set<String> set = new LinkedHashSet<>(list);           // bỏ trùng, giữ thứ tự
        List<String> back = new ArrayList<>(set);
        System.out.println(back);
        System.out.println("duplicates: " + (list.size() - set.size()));
    }
}
```

**Kết quả:**

```text
[tea, milk, bread]
duplicates: 1
```

Một mẹo tăng tốc hay dùng: có `List` lớn mà phải gọi `contains` trong vòng lặp thì chép sang `HashSet` **một lần trước vòng lặp**. Với 100.000 phần tử và 10.000 lần hỏi, thời gian giảm từ khoảng 1 giây xuống dưới 2 mili giây ([số đo ở bài 1](./01-overview.md#103-đếm-tận-mắt)).

---

## 9. Bốn bài toán kinh điển

Cả bốn đều dùng một ý: **vừa đi vừa ghi vào `Set` những gì đã gặp**.

### 9.1. Có phần tử trùng không?

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    static boolean hasDuplicate(int[] a) {
        Set<Integer> seen = new HashSet<>();
        for (int x : a) {
            if (!seen.add(x)) {
                return true;             // dừng ngay khi gặp, không cần đi hết
            }
        }
        return false;
    }

    public static void main(String[] args) {
        System.out.println(hasDuplicate(new int[]{3, 1, 4, 1, 5}));
        System.out.println(hasDuplicate(new int[]{3, 1, 4}));
    }
}
```

**Kết quả:**

```text
true
false
```

![Đi qua 3, 1, 4, 1: số 1 thứ hai đã có trong sổ nên phát hiện trùng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/09-seen.png)

So từng cặp mất `O(n²)`. Dùng sổ ghi chỉ mất `O(n)`, đổi lại tốn thêm bộ nhớ. **Đổi bộ nhớ lấy tốc độ** là ý xuyên suốt của các bài dùng `Set` và `Map`.

### 9.2. Những phần tử bị trùng

```java
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class Main {
    static Set<String> duplicates(List<String> list) {
        Set<String> seen = new HashSet<>();
        Set<String> repeated = new LinkedHashSet<>();
        for (String s : list) {
            if (!seen.add(s)) {
                repeated.add(s);         // cũng là Set, nên trùng ba lần vẫn chỉ ghi một
            }
        }
        return repeated;
    }

    public static void main(String[] args) {
        System.out.println(duplicates(List.of("An", "Binh", "An", "Chi", "Binh", "An")));
    }
}
```

**Kết quả:**

```text
[An, Binh]
```

**Đi từng tên:** An mới, Bình mới, **An** đã gặp nên ghi vào `repeated`, Chi mới, **Bình** đã gặp nên ghi, An đã gặp lần nữa nhưng `repeated` cũng là `Set` nên không ghi lại. `repeated` dùng `LinkedHashSet` để kết quả hiện theo đúng thứ tự phát hiện trùng.

### 9.3. Hai số có tổng cho trước

**Đề:** trong dãy số, có hai số nào cộng lại bằng `target` không?

**Ý tưởng:** đang cầm số `x` thì người bạn cần tìm là `target - x`. Hỏi sổ: "đã gặp người đó chưa?".

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    static String findPair(int[] a, int target) {
        Set<Integer> seen = new HashSet<>();
        for (int x : a) {
            int need = target - x;
            if (seen.contains(need)) {
                return need + " + " + x;
            }
            seen.add(x);                 // hỏi trước, ghi sau
        }
        return "none";
    }

    public static void main(String[] args) {
        System.out.println(findPair(new int[]{8, 3, 11, 6, 2}, 9));
        System.out.println(findPair(new int[]{4, 1}, 8));
    }
}
```

**Kết quả:**

```text
3 + 6
none
```

![Đích là 9: tới số 6 thì cần 3, sổ đã có 3 nên tìm thấy cặp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/09-two-sum.png)

Thứ tự **hỏi trước, ghi sau** rất quan trọng. Nếu ghi trước, dãy `{4, 1}` với đích 8 sẽ báo tìm thấy `4 + 4`, dùng một số hai lần. Đây là bài **Two Sum**, bài mở đầu nổi tiếng nhất của LeetCode (bản gốc hỏi vị trí nên dùng `Map`).

### 9.4. Dãy liên tiếp dài nhất

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Đề:** cho `{100, 4, 200, 1, 3, 2}`. Dãy số liên tiếp dài nhất là `1, 2, 3, 4`, độ dài 4. Yêu cầu `O(n)`, không được sắp xếp.

**Ý tưởng:** cho tất cả vào `Set`. Số `x` là **đầu dãy** nếu `x - 1` không có mặt. Chỉ đếm từ những số đầu dãy.

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    static int longestRun(int[] a) {
        Set<Integer> set = new HashSet<>();
        for (int x : a) {
            set.add(x);
        }
        int best = 0;
        for (int x : set) {
            if (set.contains(x - 1)) {
                continue;                // không phải đầu dãy, để dành cho số trước nó
            }
            int length = 1;
            while (set.contains(x + length)) {
                length++;
            }
            best = Math.max(best, length);
        }
        return best;
    }

    public static void main(String[] args) {
        System.out.println(longestRun(new int[]{100, 4, 200, 1, 3, 2}));
    }
}
```

**Kết quả:**

```text
4
```

![Các số 1, 2, 3, 4 đứng liền nhau, chỉ số 1 là đầu dãy vì không có số 0](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/09-longest-run.png)

Có vòng lặp lồng nhau mà vẫn là `O(n)`: nhờ dòng `continue`, mỗi số chỉ được đếm trong **một** dãy duy nhất.

---

## 10. EnumSet và Set cho nhiều luồng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 10.1. EnumSet

Phần tử là `enum` thì có một loại `Set` riêng, rất nhanh và rất gọn:

```java
import java.util.EnumSet;
import java.util.Set;

enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }

public class Main {
    public static void main(String[] args) {
        Set<Day> weekend = EnumSet.of(Day.SUN, Day.SAT);
        Set<Day> workdays = EnumSet.complementOf(EnumSet.of(Day.SAT, Day.SUN));
        Set<Day> midweek = EnumSet.range(Day.TUE, Day.THU);
        System.out.println(weekend + " " + workdays + " " + midweek);
    }
}
```

**Kết quả:**

```text
[SAT, SUN] [MON, TUE, WED, THU, FRI] [TUE, WED, THU]
```

![EnumSet là một dãy bit, mỗi ngày trong tuần một bit, bật là có](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/09-enum-bits.png)

Bên trong, `EnumSet` chỉ là **một con số `long`**, mỗi bit ứng với một hằng: bật là có, tắt là không. Vì vậy nó luôn duyệt theo thứ tự khai báo, và phép hợp, giao gần như tức thì. Dùng cho quyền hạn, trạng thái, ngày trong tuần.

### 10.2. Nhiều luồng

| Cần | Dùng |
| :--- | :--- |
| Như `HashSet` | `ConcurrentHashMap.newKeySet()` |
| Như `TreeSet` | `ConcurrentSkipListSet` |
| Rất ít ghi, rất nhiều đọc | `CopyOnWriteArraySet` |

---

## 11. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 11.1. remove trên Set số

```java
import java.util.List;
import java.util.Set;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        Set<Integer> set = new TreeSet<>(List.of(10, 20, 30));
        set.remove(1);
        System.out.println(set);
        set.remove(10);
        System.out.println(set);
    }
}
```

**Kết quả:**

```text
[10, 20, 30]
[20, 30]
```

`Set` không có vị trí nên `remove(1)` xóa **giá trị** 1, mà giá trị đó không có. Khác với `List<Integer>`, nơi `remove(1)` xóa vị trí 1.

### 11.2. Trừ hai kiểu số

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<Short> set = new HashSet<>();
        for (short i = 0; i < 5; i++) {
            set.add(i);
            set.remove(i - 1);
        }
        System.out.println(set.size());
    }
}
```

**Kết quả:**

```text
5
```

`i - 1` là phép tính trên `int`, nên `remove` nhận một `Integer`. `Short` không bao giờ bằng `Integer`, vậy không có gì bị xóa. Viết `(short) (i - 1)` thì kết quả là 1. Đây là câu đố kinh điển, cùng loại với bẫy `Long` ở [bài 8, mục 7.2](./08-equals-and-hash-code.md#72-tìm-bằng-khác-kiểu).

### 11.3. Giữ cái cũ hay cái mới?

```java
import java.util.HashSet;
import java.util.Set;

class Student {
    final String id;
    final String name;

    Student(String id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Student s && s.id.equals(id);
    }

    @Override
    public int hashCode() {
        return id.hashCode();
    }

    @Override
    public String toString() {
        return name;
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Student> set = new HashSet<>();
        set.add(new Student("SV01", "An"));
        set.add(new Student("SV01", "Tran Van An"));
        System.out.println(set);
    }
}
```

**Kết quả:**

```text
[An]
```

`Set` giữ phần tử **đầu tiên**. Muốn cập nhật tên thì phải `remove` rồi `add`, hoặc tốt hơn là dùng `Map<String, Student>`.

---

## 12. Ví dụ tổng hợp: trao đổi hình dán

**Yêu cầu:**

- Mỗi người có một album, tổng cộng 12 ô. Mở gói hình thì dán tấm mới, tấm trùng để riêng ra.
- Cho biết còn thiếu những tấm nào.
- Tìm cách trao đổi giữa hai người: mỗi người đưa tấm **mình dư** mà **người kia thiếu**.
- Hai người gộp lại đã đủ bộ chưa?

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.Set;
import java.util.TreeSet;

class Album {
    static final int TOTAL = 12;
    final String owner;
    final Set<Integer> pasted = new TreeSet<>();
    final List<Integer> spares = new ArrayList<>();       // tấm dư: List, vì có thể dư 2 tấm giống nhau

    Album(String owner) {
        this.owner = owner;
    }

    void open(int... pack) {
        for (int sticker : pack) {
            if (!pasted.add(sticker)) {                   // đã có thì vào chồng dư
                spares.add(sticker);
            }
        }
    }

    Set<Integer> missing() {
        Set<Integer> all = new TreeSet<>();
        for (int i = 1; i <= TOTAL; i++) {
            all.add(i);
        }
        all.removeAll(pasted);
        return all;
    }

    Set<Integer> canGiveTo(Album other) {
        Set<Integer> offer = new TreeSet<>(spares);       // tấm mình dư
        offer.retainAll(other.missing());                 // mà bạn đang thiếu
        return offer;
    }

    void give(Integer sticker, Album other) {
        spares.remove(sticker);                           // Integer: xóa theo giá trị
        other.open(sticker);
    }
}

public class Main {
    public static void main(String[] args) {
        Album lan = new Album("Lan");
        Album minh = new Album("Minh");
        lan.open(1, 2, 3, 2, 5, 7, 5, 9, 2);
        minh.open(2, 4, 6, 4, 8, 6, 10, 4);

        for (Album a : List.of(lan, minh)) {
            System.out.println(a.owner + " has " + a.pasted + " spares " + a.spares);
        }
        System.out.println("Lan can give " + lan.canGiveTo(minh));
        System.out.println("Minh can give " + minh.canGiveTo(lan));

        Iterator<Integer> fromLan = lan.canGiveTo(minh).iterator();
        Iterator<Integer> fromMinh = minh.canGiveTo(lan).iterator();
        while (fromLan.hasNext() && fromMinh.hasNext()) {          // đổi một lấy một
            Integer x = fromLan.next();
            Integer y = fromMinh.next();
            lan.give(x, minh);
            minh.give(y, lan);
            System.out.println("trade " + x + " <-> " + y);
        }
        System.out.println("Lan has " + lan.pasted.size() + ", Minh has " + minh.pasted.size());

        Set<Integer> together = new TreeSet<>(lan.pasted);
        together.addAll(minh.pasted);
        System.out.println("Together " + together.size() + "/" + Album.TOTAL);
    }
}
```

**Kết quả:**

```text
Lan has [1, 2, 3, 5, 7, 9] spares [2, 5, 2]
Minh has [2, 4, 6, 8, 10] spares [4, 6, 4]
Lan can give [5]
Minh can give [4, 6]
trade 5 <-> 4
Lan has 7, Minh has 6
Together 10/12
```

**Nhìn lại:**

- `pasted` là `Set` vì mỗi ô chỉ dán một tấm. `spares` là `List` vì dư hai tấm số 2 là **hai tấm thật**, bỏ đi một là mất. Trong cùng một lớp, mỗi nơi dùng đúng loại của nó.
- Câu nói "tấm mình dư mà bạn thiếu" dịch thẳng thành `retainAll`. Khi đề bài có các chữ *cả hai*, *thiếu*, *mà không*, hãy nghĩ tới phép toán tập hợp.
- `canGiveTo` trả về một `Set` **mới**, nên vừa duyệt vừa trao đổi mà không gặp `ConcurrentModificationException`.

**Tự thử thêm:** cho ba người trao đổi vòng tròn, và tính xem cần mở thêm ít nhất bao nhiêu gói để đủ bộ.

---

## 13. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Đưa lớp chưa có `equals`, `hashCode` vào `HashSet` | Vẫn bị trùng. Dùng `record` hoặc ghi đè cả hai |
| 2 | Dựa vào thứ tự của `HashSet` hoặc `Set.of` | Có thể đổi bất cứ lúc nào |
| 3 | Gọi `retainAll` thẳng trên tập gốc | Mất dữ liệu gốc. Chép ra trước |
| 4 | Viết `Set.of("a", "a")` | `IllegalArgumentException` |
| 5 | Tìm `set.get(0)` | Không có. Duyệt, hoặc chép sang `List` |
| 6 | Nghĩ `add` phần tử trùng sẽ thay cái cũ | Giữ cái cũ. Dùng `Map` nếu cần cập nhật |
| 7 | Dùng `Set` khi số lần xuất hiện có ý nghĩa | Mất dữ liệu. Dùng `List` hoặc `Map` đếm |
| 8 | Gọi `list.contains` trong vòng lặp lớn | `O(n²)`. Chép sang `HashSet` trước |
| 9 | Hai số có tổng: ghi sổ trước rồi mới hỏi | Dùng một số hai lần |
| 10 | Xóa trong for-each | `ConcurrentModificationException`. Dùng `removeIf` |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - `Set` là interface, lời hứa chính: **không có phần tử trùng**. Không có chỉ số.
> - `add` trả về `false` khi đã có. Phần tử **cũ** được giữ lại.
> - `HashSet` nhanh nhất, không thứ tự. `LinkedHashSet` giữ thứ tự thêm. `TreeSet` luôn sắp xếp.
> - Hợp `addAll`, giao `retainAll`, hiệu `removeAll`. Chép ra bản mới trước khi gọi.
> - `containsAll` kiểm tra tập con, `Collections.disjoint` kiểm tra không chung gì.
> - Trùng: nhóm `Hash` dùng `equals` và `hashCode`, `TreeSet` dùng so sánh ra 0.
> - `Set.of` ném lỗi khi truyền trùng, và thứ tự đổi mỗi lần chạy.
> - Hai `Set` bằng nhau khi cùng phần tử, **không kể thứ tự**.
> - Mẫu "đã gặp chưa": `if (!seen.add(x))`.

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 15.1. Dễ: Đoán kết quả: thêm được không?

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<String> tags = new HashSet<>();
        System.out.println(tags.add("java") + " " + tags.add("Java") + " " + tags.add("java"));
        System.out.println(tags.size());
        System.out.println(tags.remove("sql") + " " + tags.contains("java"));

        Set<Integer> a = Set.of(1, 2, 3);
        Set<Integer> b = Set.of(3, 2, 1);
        System.out.println(a.equals(b));
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`add` trả về `true` khi tập hợp **thật sự thay đổi**. Chữ hoa và chữ thường là hai chuỗi khác nhau. Hai `Set` bằng nhau thì có cần cùng thứ tự không?

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
true true false
2
false true
true
```

Giá trị trả về của `add` rất hữu ích: `if (!seen.add(x))` nghĩa là "nếu x đã gặp rồi", vừa kiểm tra vừa ghi nhận trong một lệnh.

</details>

### 15.2. Vừa: Bạn chung

Trên mạng xã hội, mỗi người có một tập bạn bè. Viết chương trình in: bạn chung của An và Bình, gợi ý kết bạn cho An (bạn của Bình mà An chưa kết bạn, và không phải chính An). Xếp theo bảng chữ cái.

**Kết quả cần in ra** với An có `{Binh, Chi, Dung}`, Bình có `{An, Chi, Em}`:

```text
Common: [Chi]
Suggest: [Em]
```

<details>
<summary><b>Gợi ý</b></summary>

Bạn chung là phần giao. Gợi ý là hiệu, rồi bỏ thêm chính An ra. Nhớ chép trước khi `retainAll`, `removeAll`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Set;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        Set<String> friendsOfAn = Set.of("Binh", "Chi", "Dung");
        Set<String> friendsOfBinh = Set.of("An", "Chi", "Em");

        Set<String> common = new TreeSet<>(friendsOfAn);
        common.retainAll(friendsOfBinh);

        Set<String> suggestions = new TreeSet<>(friendsOfBinh);
        suggestions.removeAll(friendsOfAn);
        suggestions.remove("An");

        System.out.println("Common: " + common);
        System.out.println("Suggest: " + suggestions);
    }
}
```

Quên dòng `suggestions.remove("An")` thì mạng xã hội sẽ gợi ý bạn kết bạn với chính mình. Khi trừ hai tập hợp, luôn tự hỏi: bản thân mình có nằm trong đó không?

</details>

### 15.3. Khó: Ô số Sudoku

Kiểm tra một bảng Sudoku 9x9 có hợp lệ không: không có số nào lặp lại trong cùng **hàng**, cùng **cột**, hoặc cùng **ô vuông 3x3**. Ô trống ghi là `.`. Để ngắn gọn, hãy viết sao cho chỉ duyệt bảng **một lần**.

**Kết quả cần in ra** cho bảng gốc, rồi bảng bị thêm một số 5 trùng trong ô vuông:

```text
true
false
```

<details>
<summary><b>Gợi ý</b></summary>

Với số `5` ở hàng 0, cột 4, hãy ghi vào một `Set<String>` ba dấu vết: `"5 row 0"`, `"5 col 4"`, `"5 box 0-1"`. Dấu vết nào `add` trả về `false` là đã lặp. Ô vuông của hàng `r`, cột `c` là `(r / 3) + "-" + (c / 3)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    static boolean isValid(String[] board) {
        Set<String> seen = new HashSet<>();
        for (int r = 0; r < 9; r++) {
            for (int c = 0; c < 9; c++) {
                char n = board[r].charAt(c);
                if (n == '.') {
                    continue;
                }
                boolean fresh = seen.add(n + " row " + r)
                        & seen.add(n + " col " + c)
                        & seen.add(n + " box " + r / 3 + "-" + c / 3);
                if (!fresh) {
                    return false;
                }
            }
        }
        return true;
    }

    public static void main(String[] args) {
        String[] board = {
                "53..7....", "6..195...", ".98....6.",
                "8...6...3", "4..8.3..1", "7...2...6",
                ".6....28.", "...419..5", "....8..79"
        };
        System.out.println(isValid(board));

        board[2] = ".985...6.";      // số 5 ở cột 3, trùng ô vuông với số 5 của hàng 1
        System.out.println(isValid(board));
    }
}
```

Mẹo ở đây là **biến câu hỏi thành một chuỗi**, rồi để `Set` nhớ hộ. Dùng `&` thay cho `&&` để cả ba lệnh `add` đều chạy. Dùng `&&` vẫn đúng với bài này, vì gặp trùng là dừng luôn.

</details>

---

## 16. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> <code>Set</code> khác <code>List</code> ở những điểm nào?</summary>

`Set` không cho phần tử trùng, không có chỉ số, và không hứa giữ thứ tự. `List` thì ngược lại cả ba.

</details>

<details>
<summary><b>Câu 2:</b> <code>Set</code> thêm phương thức gì mới so với <code>Collection</code>?</summary>

Gần như không có. Nó thêm quy định: không trùng, và hai `Set` bằng nhau khi cùng phần tử bất kể thứ tự.

</details>

<details>
<summary><b>Câu 3:</b> Kể ba lớp cài đặt <code>Set</code> chính và thứ tự duyệt của chúng.</summary>

`HashSet`: không đoán trước được. `LinkedHashSet`: theo lúc thêm. `TreeSet`: tăng dần.

</details>

<details>
<summary><b>Câu 4:</b> Không có lý do đặc biệt thì chọn lớp nào?</summary>

`HashSet`, vì nhanh nhất và ít yêu cầu nhất. Cần giữ thứ tự thêm vào thì đổi sang `LinkedHashSet`, cần luôn sắp xếp thì đổi sang `TreeSet`. Phần code còn lại không phải sửa.

</details>

### Thao tác

<details>
<summary><b>Câu 5:</b> <code>add</code> trả về gì? Dùng giá trị đó làm gì?</summary>

`true` nếu phần tử được thêm, `false` nếu đã có. Dùng để phát hiện trùng: `if (!set.add(x))`.

</details>

<details>
<summary><b>Câu 6:</b> Thêm phần tử trùng thì <code>Set</code> giữ cái cũ hay cái mới?</summary>

Giữ cái cũ, bỏ cái mới. `add` trả về `false` để báo điều đó. Muốn thay bằng cái mới thì `remove` trước rồi mới `add`.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao <code>Set</code> không có <code>get(i)</code>?</summary>

Vì phần tử không có vị trí. Cần thì duyệt, hoặc chép sang `List`.

</details>

<details>
<summary><b>Câu 8:</b> Muốn lấy ra đối tượng theo mã thì <code>Set</code> có hợp không?</summary>

Không. `Set` chỉ trả lời có hay không. Dùng `Map` với khóa là mã.

</details>

<details>
<summary><b>Câu 9:</b> <code>set.remove(1)</code> trên <code>Set&lt;Integer&gt;</code> xóa vị trí 1 hay giá trị 1?</summary>

Giá trị 1, vì `Set` không có thao tác theo vị trí. Khác với `List<Integer>`, nơi `remove(1)` xóa theo vị trí. Đây là câu hay bị hỏi mẹo.

</details>

### Phép toán

<details>
<summary><b>Câu 10:</b> Hợp, giao, hiệu của hai tập hợp dùng phương thức nào?</summary>

Hợp: `addAll`. Giao: `retainAll`. Hiệu: `removeAll`. Cả ba đều **sửa thẳng** tập hợp đang gọi, nên hãy chép ra một `Set` mới trước nếu còn cần bản gốc.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao nên chép ra một bản trước khi gọi các phương thức trên?</summary>

Vì chúng sửa thẳng tập hợp đang gọi, gọi trên bản gốc là mất dữ liệu gốc.

</details>

<details>
<summary><b>Câu 12:</b> Phép toán nào thay đổi kết quả khi đổi chỗ hai bên?</summary>

Phép hiệu: `a` trừ `b` khác `b` trừ `a`. Ví dụ `{1, 2}` trừ `{2, 3}` còn `{1}`, đổi chỗ thì còn `{3}`. Hợp và giao thì đổi chỗ không ảnh hưởng gì.

</details>

<details>
<summary><b>Câu 13:</b> Kiểm tra một người có đủ mọi kỹ năng yêu cầu bằng một dòng?</summary>

`skills.containsAll(required)`. Đọc là "các kỹ năng của tôi có chứa hết những thứ được yêu cầu không". Danh sách yêu cầu rỗng thì kết quả là `true`.

</details>

<details>
<summary><b>Câu 14:</b> Kiểm tra hai tập hợp không có gì chung?</summary>

`Collections.disjoint(a, b)`. Kết quả là `true` khi không có phần tử chung nào. Viết bằng `retainAll` cũng ra, nhưng phải tạo thêm một bản sao.

</details>

<details>
<summary><b>Câu 15:</b> Tính hiệu đối xứng (có ở đúng một bên) thế nào?</summary>

Lấy hợp trừ đi giao, hoặc hợp của hai phép hiệu. Ví dụ `{1, 2}` và `{2, 3}` ra `{1, 3}`. Dùng để tìm chỗ khác nhau giữa hai danh sách, như ai mới vào và ai đã rời nhóm.

</details>

### Trùng và bằng nhau

<details>
<summary><b>Câu 16:</b> <code>HashSet</code> và <code>TreeSet</code> xác định phần tử trùng khác nhau thế nào?</summary>

`HashSet` dùng `hashCode` và `equals`. `TreeSet` dùng `compareTo` hoặc `Comparator`, kết quả 0 là trùng.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao <code>HashSet&lt;Student&gt;</code> vẫn chứa hai sinh viên cùng mã?</summary>

Vì lớp `Student` chưa ghi đè `equals` và `hashCode`, nên hai đối tượng bị coi là khác nhau.

</details>

<details>
<summary><b>Câu 18:</b> Loại trùng không phân biệt hoa thường bằng lớp nào?</summary>

`new TreeSet<>(String.CASE_INSENSITIVE_ORDER)`, hoặc đổi mọi chuỗi sang chữ thường rồi bỏ vào `HashSet`.

</details>

<details>
<summary><b>Câu 19:</b> <code>HashSet</code> chứa 1, 2, 3 có bằng <code>TreeSet</code> chứa 3, 2, 1 không?</summary>

Có. Hai `Set` bằng nhau khi cùng phần tử, không kể thứ tự hay lớp.

</details>

### Set.of

<details>
<summary><b>Câu 20:</b> <code>Set.of("a", "a")</code> cho kết quả gì?</summary>

Ném `IllegalArgumentException` vì có phần tử trùng. Lời nhắn là `duplicate element: a`. Bạn đã tự tay liệt kê từng phần tử, nên viết trùng gần như chắc chắn là gõ nhầm.

</details>

<details>
<summary><b>Câu 21:</b> <code>Set.copyOf(list)</code> xử lý phần tử trùng thế nào?</summary>

Tự bỏ trùng, không ném lỗi. Khác với `Set.of`, vì ở đây dữ liệu tới từ một danh sách có sẵn. Danh sách có `null` thì vẫn ném `NullPointerException`.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao thứ tự của <code>Set.of</code> thay đổi giữa các lần chạy?</summary>

Java cố ý trộn ngẫu nhiên để lập trình viên không viết code phụ thuộc vào thứ tự đó.

</details>

### Bài toán

<details>
<summary><b>Câu 23:</b> Kiểm tra mảng có phần tử trùng trong <code>O(n)</code>?</summary>

Duyệt và `add` từng phần tử vào `HashSet`, gặp lần `add` trả về `false` thì có trùng.

</details>

<details>
<summary><b>Câu 24:</b> Cách ngắn nhất để biết danh sách có trùng không?</summary>

So `new HashSet<>(list).size()` với `list.size()`. Ngắn, nhưng luôn phải đi hết danh sách.

</details>

<details>
<summary><b>Câu 25:</b> Hai số có tổng bằng <code>target</code>: ý tưởng dùng <code>Set</code>?</summary>

Với mỗi số `x`, hỏi `Set` đã có `target - x` chưa. Chưa thì thêm `x` vào.

</details>

<details>
<summary><b>Câu 26:</b> Trong bài trên, vì sao phải hỏi trước rồi mới thêm?</summary>

Để không dùng một số hai lần, ví dụ `4 + 4` khi chỉ có một số 4.

</details>

<details>
<summary><b>Câu 27:</b> Dãy số liên tiếp dài nhất trong <code>O(n)</code>: mẹo chính là gì?</summary>

Chỉ đếm từ những số là đầu dãy, tức là `x - 1` không có trong `Set`. Nhờ vậy mỗi số chỉ được đếm một lần.

</details>

<details>
<summary><b>Câu 28:</b> Cách dùng <code>Set</code> để tăng tốc đổi lấy cái gì?</summary>

Đổi bộ nhớ lấy tốc độ: tốn thêm `O(n)` bộ nhớ để giảm từ `O(n²)` xuống `O(n)`.

</details>

### Mở rộng

<details>
<summary><b>Câu 29:</b> <code>EnumSet</code> là gì, vì sao nhanh?</summary>

`Set` dành riêng cho `enum`. Bên trong là một dãy bit, mỗi hằng một bit, nên thêm, xóa, hợp, giao đều rất nhanh.

</details>

<details>
<summary><b>Câu 30:</b> Cần một <code>Set</code> an toàn cho nhiều luồng thì dùng gì?</summary>

`ConcurrentHashMap.newKeySet()`, hoặc `ConcurrentSkipListSet` nếu cần sắp xếp.

</details>

---

| [« Bài 8: So sánh đối tượng (equals và hashCode)](./08-equals-and-hash-code.md) | [Về đầu trang](#bài-9-tập-hợp-set) | [Bài 10: Tập hợp băm (HashSet) »](./10-hash-set.md) |
| :--- | :---: | ---: |
