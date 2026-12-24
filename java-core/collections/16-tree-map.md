# Bài 16: Bảng tra cứu sắp xếp (TreeMap)

> **Java Core · Collections · Bài 16/17**
>
> `HashMap` chỉ trả lời được khi bạn đưa **đúng khóa**. Nhưng ngoài đời, câu hỏi thường lửng lơ hơn: đi 5,4 km thì tính giá nào? Lúc 9 giờ 17 giá vàng là bao nhiêu? Tháng này tiêu hết mấy triệu? `TreeMap` giữ khóa luôn được sắp xếp, nên nó trả lời được cả những câu hỏi mà khóa **không có trong bảng**: tìm khóa gần nhất, và lấy cả một khoảng.

**Sau bài này bạn sẽ nắm được:**

- [x] Dùng `floorEntry`, `ceilingEntry` để tra theo bậc
- [x] Lấy một khoảng bằng `subMap`, `headMap`, `tailMap`
- [x] Vì sao `Comparator` sai có thể ghi đè nhầm dữ liệu
- [x] Tự viết cây tìm kiếm có cả thao tác **xóa**
- [x] Giải bài tính phí theo bậc, dữ liệu theo thời điểm, giờ cao điểm
- [x] Chọn giữa `HashMap`, `LinkedHashMap` và `TreeMap`

**Bản đồ bài học:**

```mermaid
mindmap
  root((TreeMap))
    Đặc điểm
      Khóa luôn sắp xếp
      Log n
    Tra gần nhất
      floorEntry
      ceilingEntry
      firstEntry
    Lấy khoảng
      headMap
      tailMap
      subMap
    Bên trong
      Cây đỏ đen
      Xóa ba trường hợp
    Bài toán
      Phí theo bậc
      Giá theo thời điểm
      Giờ cao điểm
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ **bảng giá taxi**: tìm bậc lớn nhất mà không vượt quá quãng đường của mình. Một câu đó là `floorEntry`.
> 2. Khi dạy, đưa bảng giá thật của một hãng giao hàng lên màn hình và hỏi "5,4 km thì trả bao nhiêu?". Rồi hỏi tiếp: "`HashMap.get(5.4)` ra gì?".
> 3. Đã học [TreeSet](./12-tree-set.md) thì mục 1 tới 3 đọc rất nhanh. Dành thời gian cho [mục 5](#5-tự-viết-và-học-cách-xóa) và [mục 8](#8-bài-toán).

> [!NOTE]
> **Kiến thức cần có trước:** [Map](./13-map.md) và [TreeSet](./12-tree-set.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [TreeMap là gì?](#1-treemap-là-gì)
2. [Những câu hỏi chỉ TreeMap trả lời được](#2-những-câu-hỏi-chỉ-treemap-trả-lời-được)
3. [Khóa trùng nghĩa là so sánh ra 0](#3-khóa-trùng-nghĩa-là-so-sánh-ra-0)
4. [Bên trong: cây đỏ đen](#4-bên-trong-cây-đỏ-đen)
5. [Tự viết, và học cách xóa](#5-tự-viết-và-học-cách-xóa)
6. [Tốc độ](#6-tốc-độ)
7. [So sánh ba loại Map](#7-so-sánh-ba-loại-map)
8. [Bài toán](#8-bài-toán)
9. [Những chi tiết hay bị hỏi](#9-những-chi-tiết-hay-bị-hỏi)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Ví dụ tổng hợp: sổ chi tiêu](#11-ví-dụ-tổng-hợp-sổ-chi-tiêu)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán cơm dán bảng phí giao hàng:

| Từ km thứ | Phí |
| ---: | ---: |
| 0 | 15.000 |
| 3 | 20.000 |
| 7 | 30.000 |
| 15 | 50.000 |

Nhà bạn cách quán **5,4 km**. Nhìn bảng, bạn trả lời ngay: 20.000. Nhưng khoan, trong bảng **không hề có dòng 5,4**. Vậy bạn đã làm gì?

Bạn tìm dòng **lớn nhất mà không vượt quá 5,4**, đó là dòng 3. Bạn làm được vì bảng **đã sắp xếp**. Nếu các dòng bị xáo trộn, bạn phải đọc hết bảng.

`HashMap` là tấm bảng bị xáo trộn: hỏi đúng `3` thì trả lời tức thì, hỏi `5,4` thì chịu. `TreeMap` là tấm bảng ngay ngắn trên tường.

![Bảng phí giao hàng: 5,4 km rơi vào bậc bắt đầu từ 3 km, phí 20.000](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/16-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Bậc (tier)** | Một khoảng có chung giá trị | "Từ 3 tới dưới 7 km" |
| **`floorEntry(k)`** | Cặp có khóa lớn nhất mà không quá `k` | Bậc phí của quãng đường `k` |
| **`ceilingEntry(k)`** | Cặp có khóa nhỏ nhất mà không dưới `k` | Chuyến xe kế tiếp kể từ giờ `k` |
| **Khung nhìn khoảng** | Nhìn vào một đoạn của bảng gốc | Che bớt bảng, chỉ chừa vài dòng |
| **Cây đỏ đen** | Cây tìm kiếm tự cân bằng | Học ở [bài 12](./12-tree-set.md#44-cây-đỏ-đen-làm-gì) |
| **Người kế vị (successor)** | Khóa nhỏ nhất trong những khóa lớn hơn | Người đứng ngay sau trong hàng |
| **Đường quét (sweep line)** | Đi qua các mốc thời gian theo thứ tự | Lướt ngón tay trên lịch từ trái sang phải |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 7, 8.1 | Dùng được `TreeMap` để tra theo bậc và theo khoảng |
| **Lần hai** | 3, 4, 6, 8.2, 8.3, 11 | Tránh bẫy ghi đè, giải bài toán theo thời gian |
| **Khi ôn phỏng vấn** | 5, 9, 10 | Tự viết được phép xóa, trả lời câu hỏi mở rộng |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. TreeMap là gì?

### 1.1. Đặc điểm

| Đặc điểm | |
| :--- | :--- |
| Thứ tự | Theo **khóa**, tăng dần, hoặc theo `Comparator` bạn đưa |
| `get`, `put`, `remove`, `floorEntry` | `O(log n)` |
| Khóa `null` | Không, với thứ tự tự nhiên |
| Giá trị `null` | Được |
| Khóa cần có | `Comparable`, hoặc đưa `Comparator` |
| An toàn khi nhiều luồng cùng sửa | Không |

### 1.2. Cách tạo

```java
import java.util.Comparator;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> prices = Map.of("mocha", 50, "latte", 45, "soda", 30);

        TreeMap<String, Integer> byName = new TreeMap<>(prices);
        System.out.println(byName);

        TreeMap<String, Integer> reversed = new TreeMap<>(Comparator.reverseOrder());
        reversed.putAll(prices);
        System.out.println(reversed);
    }
}
```

**Kết quả:**

```text
{latte=45, mocha=50, soda=30}
{soda=30, mocha=50, latte=45}
```

> [!IMPORTANT]
> `TreeMap` xếp theo **khóa**, không bao giờ theo giá trị. Muốn xếp theo giá trị thì xem [bài 13, mục 6](./13-map.md#6-sắp-xếp-map-theo-giá-trị).

---

## 2. Những câu hỏi chỉ TreeMap trả lời được

### 2.1. Tra gần nhất

Nếu đã học bốn người hàng xóm của `TreeSet` thì chỉ cần thêm đuôi `Key` hoặc `Entry`:

| Câu hỏi | Chỉ lấy khóa | Lấy cả cặp |
| :--- | :--- | :--- |
| Lớn nhất mà **không quá** `k` | `floorKey(k)` | **`floorEntry(k)`** |
| Nhỏ nhất mà **không dưới** `k` | `ceilingKey(k)` | **`ceilingEntry(k)`** |
| Lớn nhất mà **nhỏ hơn hẳn** `k` | `lowerKey(k)` | `lowerEntry(k)` |
| Nhỏ nhất mà **lớn hơn hẳn** `k` | `higherKey(k)` | `higherEntry(k)` |
| Đầu tiên, cuối cùng | `firstKey()`, `lastKey()` | `firstEntry()`, `lastEntry()` |

```java
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        TreeMap<Integer, String> buses = new TreeMap<>();     // phút trong ngày -> tuyến
        buses.put(7 * 60, "A");
        buses.put(7 * 60 + 30, "B");
        buses.put(8 * 60 + 15, "C");

        int now = 7 * 60 + 20;
        System.out.println("just left: " + buses.floorEntry(now));
        System.out.println("next bus:  " + buses.ceilingEntry(now));

        Map.Entry<Integer, String> late = buses.ceilingEntry(9 * 60);
        System.out.println(late == null ? "no more buses today" : late.getValue());
    }
}
```

**Kết quả:**

```text
just left: 420=A
next bus:  450=B
no more buses today
```

![Trục giờ: lúc 7 giờ 20, floorEntry là chuyến 7 giờ, ceilingEntry là chuyến 7 giờ 30](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/16-nearest.png)

Không có ai phù hợp thì trả về `null`. Riêng `firstKey()`, `lastKey()` ném `NoSuchElementException` khi rỗng, còn `firstEntry()`, `lastEntry()` trả về `null`.

### 2.2. Lấy theo khoảng

```java
import java.util.List;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        TreeMap<Integer, String> history = new TreeMap<>();
        history.put(1945, "independence");
        history.put(1954, "Dien Bien Phu");
        history.put(1975, "reunification");
        history.put(1986, "Doi Moi");
        history.put(2007, "WTO");

        System.out.println(history.headMap(1954).keySet());                 // trước 1954
        System.out.println(history.tailMap(1986).keySet());                 // từ 1986
        System.out.println(history.subMap(1950, 1986).keySet());            // từ 1950 tới trước 1986
        System.out.println(history.subMap(1950, true, 1986, true).keySet());
        System.out.println(history.descendingMap().firstEntry());
    }
}
```

**Kết quả:**

```text
[1945]
[1986, 2007]
[1954, 1975]
[1954, 1975, 1986]
2007=WTO
```

![Trục năm: headMap lấy phía trước, tailMap lấy phía sau, subMap lấy ở giữa, bỏ đầu phải](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/16-ranges.png)

Mặc định **lấy đầu trái, bỏ đầu phải**, và tất cả là **khung nhìn**: `history.headMap(1954).clear()` xóa thật các cặp trong bảng gốc.

### 2.3. Lấy ra lần lượt từ nhỏ tới lớn

```java
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        TreeMap<Integer, String> todo = new TreeMap<>();
        todo.put(3, "sleep");
        todo.put(1, "homework");
        todo.put(2, "dinner");
        while (!todo.isEmpty()) {
            var next = todo.pollFirstEntry();          // lấy ra và xóa
            System.out.print(next.getKey() + "." + next.getValue() + " ");
        }
        System.out.println(todo);
    }
}
```

**Kết quả:**

```text
1.homework 2.dinner 3.sleep {}
```

> [!NOTE]
> Cặp mà `floorEntry`, `firstEntry`... trả về là **ảnh chụp**, gọi `setValue` trên nó thì bị `UnsupportedOperationException`. Muốn sửa thì gọi `map.put(e.getKey(), giá trị mới)`.

---

## 3. Khóa trùng nghĩa là so sánh ra 0

Giống [TreeSet](./12-tree-set.md#3-trùng-nghĩa-là-so-sánh-ra-0), `TreeMap` không hỏi `equals`. So ra 0 là cùng một khóa, và `put` sẽ **ghi đè giá trị**:

```java
import java.util.Comparator;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        TreeMap<String, Integer> wrong = new TreeMap<>(Comparator.comparingInt(String::length));
        wrong.put("An", 90);
        wrong.put("Binh", 70);
        wrong.put("Ha", 55);                         // dài 2 chữ như An: ghi đè điểm của An
        System.out.println(wrong);

        TreeMap<String, Integer> right = new TreeMap<>(
                Comparator.comparingInt(String::length).thenComparing(Comparator.naturalOrder()));
        right.put("An", 90);
        right.put("Binh", 70);
        right.put("Ha", 55);
        System.out.println(right);
    }
}
```

**Kết quả:**

```text
{An=55, Binh=70}
{An=90, Ha=55, Binh=70}
```

![Comparator chỉ so độ dài: Ha ghi đè điểm của An, bảng hiện An được 55 điểm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/16-overwrite.png)

Hậu quả còn tệ hơn `TreeSet`. `TreeSet` chỉ mất phần tử. Ở đây bảng nói rằng **An được 55 điểm**, một thông tin **sai**, vì `put` thay giá trị nhưng giữ khóa cũ.

**Nhưng cũng có lúc đây là điều ta muốn:** bảng không phân biệt hoa thường.

```java
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        TreeMap<String, String> headers = new TreeMap<>(String.CASE_INSENSITIVE_ORDER);
        headers.put("Content-Type", "text/html");
        System.out.println(headers.get("content-type"));
        headers.put("CONTENT-TYPE", "application/json");
        System.out.println(headers);
    }
}
```

**Kết quả:**

```text
text/html
{Content-Type=application/json}
```

Tiêu đề HTTP không phân biệt hoa thường, nên cách này rất hay gặp trong các thư viện web.

---

## 4. Bên trong: cây đỏ đen

`TreeMap` là **cây tìm kiếm tự cân bằng** đã học ở [bài 12, mục 4](./12-tree-set.md#4-bên-trong-cây-tìm-kiếm). `TreeSet` chỉ là lớp vỏ bọc bên ngoài nó. Mỗi nút giữ thêm giá trị:

```java
static class Entry<K, V> {
    K key;
    V value;
    Entry<K, V> left;        // mọi khóa nhỏ hơn
    Entry<K, V> right;       // mọi khóa lớn hơn
    Entry<K, V> parent;
    boolean color;           // đỏ hoặc đen, để giữ cân bằng
}
```

`floorEntry(5.4)` đi trong cây như thế nào? Y hệt lúc tìm, chỉ thêm một việc: mỗi khi **rẽ phải** thì ghi nhớ nút vừa đi qua làm ứng viên.

![Tìm floorEntry 5,4: ở 3 thì nhớ 3 và rẽ phải, ở 7 thì rẽ trái, hết đường nên đáp án là 3](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/16-floor-path.png)

1. Ở nút 3: 5,4 lớn hơn. **Nhớ 3**, rẽ phải xem có ai sát hơn không.
2. Ở nút 7: 5,4 nhỏ hơn. 7 quá lớn, rẽ trái.
3. Hết đường. Ứng viên đang nhớ là **3**, và đó là đáp án.

---

## 5. Tự viết, và học cách xóa

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Ở [bài 12, mục 5](./12-tree-set.md#5-tự-viết-một-cây-tìm-kiếm) bạn đã viết thêm và tìm. Còn thiếu thao tác khó nhất, cũng là câu hỏi phỏng vấn hay gặp: **xóa một nút**. Có ba trường hợp:

![Ba trường hợp xóa: nút lá thì bỏ, nút một con thì đưa con lên, nút hai con thì thay bằng người kế vị](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/16-delete.png)

| Nút cần xóa có | Cách làm |
| :--- | :--- |
| Không con | Bỏ đi là xong |
| Một con | Cho con đó lên thay chỗ |
| **Hai con** | Tìm **người kế vị**: khóa nhỏ nhất bên phải. Chép nó vào chỗ cần xóa, rồi xóa nó ở chỗ cũ |

Vì sao là người kế vị? Nó lớn hơn mọi khóa bên trái, và nhỏ hơn mọi khóa còn lại bên phải, nên đứng vào đó thì quy tắc "trái nhỏ, phải lớn" vẫn đúng. Và nó chắc chắn không có con trái, nên xóa nó ở chỗ cũ luôn rơi vào một trong hai trường hợp dễ.

```java
class MyTreeMap<K extends Comparable<K>, V> {
    private static class Node<K, V> {
        K key;
        V value;
        Node<K, V> left;
        Node<K, V> right;

        Node(K key, V value) {
            this.key = key;
            this.value = value;
        }
    }

    private Node<K, V> root;

    void put(K key, V value) {
        root = put(root, key, value);
    }

    private Node<K, V> put(Node<K, V> n, K key, V value) {
        if (n == null) {
            return new Node<>(key, value);           // chỗ trống: đặt vào
        }
        int c = key.compareTo(n.key);
        if (c < 0) {
            n.left = put(n.left, key, value);
        } else if (c > 0) {
            n.right = put(n.right, key, value);
        } else {
            n.value = value;                         // cùng khóa: ghi đè
        }
        return n;
    }

    V floorValue(K key) {
        V best = null;
        for (Node<K, V> n = root; n != null; ) {
            int c = key.compareTo(n.key);
            if (c == 0) {
                return n.value;
            }
            if (c < 0) {
                n = n.left;
            } else {
                best = n.value;                      // ứng viên
                n = n.right;
            }
        }
        return best;
    }

    void remove(K key) {
        root = remove(root, key);
    }

    private Node<K, V> remove(Node<K, V> n, K key) { // trả về gốc mới của nhánh này
        if (n == null) {
            return null;
        }
        int c = key.compareTo(n.key);
        if (c < 0) {
            n.left = remove(n.left, key);
            return n;
        }
        if (c > 0) {
            n.right = remove(n.right, key);
            return n;
        }
        if (n.left == null) {
            return n.right;                          // không con, hoặc chỉ có con phải
        }
        if (n.right == null) {
            return n.left;                           // chỉ có con trái
        }
        Node<K, V> next = n.right;                   // hai con: tìm người kế vị
        while (next.left != null) {
            next = next.left;
        }
        n.key = next.key;
        n.value = next.value;
        n.right = remove(n.right, next.key);
        return n;
    }

    private String show(Node<K, V> n) {
        if (n == null) {
            return "";
        }
        if (n.left == null && n.right == null) {
            return n.key.toString();
        }
        return n.key + "(" + show(n.left) + "," + show(n.right) + ")";
    }

    @Override
    public String toString() {
        return show(root);                           // cha(con trái,con phải)
    }
}

public class Main {
    public static void main(String[] args) {
        MyTreeMap<Integer, String> m = new MyTreeMap<>();
        for (int k : new int[]{50, 25, 75, 12, 37, 62, 87, 55}) {
            m.put(k, "v" + k);
        }
        System.out.println(m + "  floor 60: " + m.floorValue(60));
        m.remove(12);
        System.out.println("remove 12 (leaf):         " + m);
        m.remove(25);
        System.out.println("remove 25 (one child):    " + m);
        m.remove(50);
        System.out.println("remove 50 (two children): " + m);
    }
}
```

**Kết quả:**

```text
50(25(12,37),75(62(55,),87))  floor 60: v55
remove 12 (leaf):         50(25(,37),75(62(55,),87))
remove 25 (one child):    50(37,75(62(55,),87))
remove 50 (two children): 55(37,75(62,87))
```

Đọc `50(25(12,37),75(62(55,),87))` là: gốc 50, bên trái là 25 có hai con 12 và 37, bên phải là 75. Sau khi xóa 50, người kế vị **55** lên làm gốc.

`TreeMap` thật cũng xóa bằng người kế vị, rồi thêm một bước đổi màu và xoay để giữ cân bằng.

---

## 6. Tốc độ

Đo với 1 triệu cặp trên máy của mình:

| Việc | `HashMap` | `TreeMap` |
| :--- | ---: | ---: |
| `put` 1 triệu cặp | 200 tới 300 ms | 1.500 tới 1.660 ms |
| `get` 1 triệu lần | 66 tới 74 ms | 1.270 tới 1.640 ms |
| **Hỏi 100 khoảng, mỗi khoảng 100 khóa** | 1.320 tới 1.960 ms | **1 tới 5 ms** |
| Bộ nhớ mỗi cặp | Khoảng 41 byte | Khoảng 40 byte |

![TreeMap chậm hơn khoảng 20 lần khi tra một khóa, nhưng nhanh hơn hàng trăm lần khi hỏi theo khoảng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/16-speed.png)

Hai dòng in đậm và không in đậm kể hai câu chuyện trái ngược. Tra **đúng một khóa** thì `TreeMap` chậm hơn khoảng 20 lần (dù mỗi lần vẫn chỉ hơn một phần triệu giây). Hỏi **theo khoảng** thì nó nhanh hơn hàng trăm lần, vì `HashMap` phải nhìn cả triệu cặp cho mỗi câu hỏi.

Chọn cái nào là tùy **câu hỏi** của bạn, không phải tùy cái nào "nhanh hơn".

| Thao tác | Tốc độ |
| :--- | :---: |
| `get`, `put`, `remove`, `containsKey` | `O(log n)` |
| `floorEntry`, `ceilingEntry`, `firstEntry`, `lastEntry` | `O(log n)` |
| Duyệt hết theo thứ tự | `O(n)` |
| Duyệt một khoảng có `k` cặp | `O(log n + k)` |
| `subMap(...).size()` | `O(k)`, phải đếm |

---

## 7. So sánh ba loại Map

| | `HashMap` | `LinkedHashMap` | `TreeMap` |
| :--- | :---: | :---: | :---: |
| Bên trong | Bảng băm | Bảng băm và dây | Cây đỏ đen |
| Thứ tự | Không hứa | Lúc thêm, hoặc lúc truy cập | Theo khóa |
| `get`, `put` | `O(1)` | `O(1)` | `O(log n)` |
| Tra gần nhất, lấy khoảng | Không | Không | **Có** |
| Khóa cần có | `equals`, `hashCode` | `equals`, `hashCode` | `Comparable` hoặc `Comparator` |
| Khóa `null` | Được một | Được một | Không |
| Dùng khi | Mặc định | Cần thứ tự ổn định, làm LRU | Cần sắp xếp, tra theo bậc, theo khoảng |

![Đi theo câu hỏi: tra đúng khóa, giữ thứ tự thêm, hay tra gần nhất và theo khoảng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/16-choose.png)

Chỉ cần in ra theo thứ tự **một lần** ở cuối thì cứ dùng `HashMap`, lúc in mới `new TreeMap<>(map)`.

---

## 8. Bài toán

### 8.1. Phí theo bậc

Câu chuyện mở đầu, viết thành code:

```java
import java.util.TreeMap;

public class Main {
    static final TreeMap<Double, Integer> FEES = new TreeMap<>();

    static {
        FEES.put(0.0, 15_000);
        FEES.put(3.0, 20_000);
        FEES.put(7.0, 30_000);
        FEES.put(15.0, 50_000);
    }

    static int fee(double km) {
        if (km < 0) {
            throw new IllegalArgumentException("negative distance: " + km);
        }
        return FEES.floorEntry(km).getValue();     // luôn có, vì bậc đầu bắt đầu từ 0
    }

    public static void main(String[] args) {
        for (double km : new double[]{0.5, 3, 5.4, 6.99, 100}) {
            System.out.println(km + " km -> " + fee(km));
        }
    }
}
```

**Kết quả:**

```text
0.5 km -> 15000
3.0 km -> 20000
5.4 km -> 20000
6.99 km -> 20000
100.0 km -> 50000
```

So với một chuỗi `if (km < 3) ... else if (km < 7) ...`: bảng phí giờ là **dữ liệu**, không phải code. Đọc nó từ database hay file cấu hình được, thêm bậc mới không phải sửa logic. Xếp loại học lực, thuế, giảm giá theo số lượng đều cùng một khuôn.

### 8.2. Giá trị theo thời điểm

**Đề:** thiết kế kho lưu trữ nhớ **mọi phiên bản** của một giá trị. Hỏi "lúc `t` thì giá trị là gì?" phải trả về bản mới nhất tính tới lúc đó.

```java
import java.util.HashMap;
import java.util.Map;
import java.util.TreeMap;

class VersionedStore {
    private final Map<String, TreeMap<Integer, String>> data = new HashMap<>();

    void set(String key, String value, int time) {
        data.computeIfAbsent(key, k -> new TreeMap<>()).put(time, value);
    }

    String get(String key, int time) {
        TreeMap<Integer, String> versions = data.get(key);
        if (versions == null) {
            return null;
        }
        Map.Entry<Integer, String> e = versions.floorEntry(time);
        return e == null ? null : e.getValue();
    }
}

public class Main {
    public static void main(String[] args) {
        VersionedStore prices = new VersionedStore();
        prices.set("gold", "78", 9);
        prices.set("gold", "81", 14);
        System.out.println("at 8:  " + prices.get("gold", 8));
        System.out.println("at 9:  " + prices.get("gold", 9));
        System.out.println("at 12: " + prices.get("gold", 12));
        System.out.println("at 20: " + prices.get("gold", 20));
        System.out.println("silver: " + prices.get("silver", 20));
    }
}
```

**Kết quả:**

```text
at 8:  null
at 9:  78
at 12: 78
at 20: 81
silver: null
```

![HashMap theo tên, mỗi tên có một TreeMap theo thời gian: hỏi lúc 12 giờ thì floorEntry ra bản lúc 9 giờ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/16-versions.png)

Hai loại `Map` lồng nhau, mỗi loại đúng việc của mình: **tên** thì tra chính xác nên dùng `HashMap`, **thời gian** thì tra gần nhất nên dùng `TreeMap`.

### 8.3. Lúc nào quán đông nhất?

**Đề:** biết giờ vào và giờ ra của từng khách, tìm lúc đông nhất và có bao nhiêu người.

**Ý tưởng: đường quét.** Đừng đếm theo từng phút. Số người chỉ thay đổi ở những **mốc** có ai đó vào hoặc ra. Ghi `+1` tại giờ vào, `-1` tại giờ ra, rồi đi qua các mốc theo thứ tự thời gian và cộng dồn.

```java
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        int[][] visits = {{9, 12}, {10, 11}, {11, 14}, {11, 13}, {13, 15}};    // {vào, ra}

        TreeMap<Integer, Integer> change = new TreeMap<>();
        for (int[] v : visits) {
            change.merge(v[0], 1, Integer::sum);
            change.merge(v[1], -1, Integer::sum);
        }
        System.out.println(change);

        int inside = 0;
        int most = 0;
        int busiest = -1;
        for (Map.Entry<Integer, Integer> e : change.entrySet()) {              // đúng thứ tự thời gian
            inside += e.getValue();
            if (inside > most) {
                most = inside;
                busiest = e.getKey();
            }
        }
        System.out.println(most + " guests, from " + busiest + "h");
    }
}
```

**Kết quả:**

```text
{9=1, 10=1, 11=1, 12=-1, 13=0, 14=-1, 15=-1}
3 guests, from 11h
```

![Mỗi khách là một đoạn trên trục giờ, cộng dồn các mốc +1 và -1 ra số người, cao nhất từ 11 giờ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/16-sweep.png)

Cùng khuôn này giải được: cần bao nhiêu phòng họp, bao nhiêu xe đậu cùng lúc, bao nhiêu máy chủ là đủ. Người ra lúc 11 giờ và người vào lúc 11 giờ được gộp chung một mốc, nên không bị đếm chồng.

---

## 9. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 9.1. Khóa null

```java
import java.util.Comparator;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        try {
            new TreeMap<String, Integer>().put(null, 1);
        } catch (NullPointerException e) {
            System.out.println("null key not allowed");
        }
        TreeMap<String, Integer> m = new TreeMap<>(Comparator.nullsFirst(Comparator.naturalOrder()));
        m.put("a", 1);
        m.put(null, 0);
        System.out.println(m);
    }
}
```

**Kết quả:**

```text
null key not allowed
{null=0, a=1}
```

Đưa `Comparator` biết xử lý `null` thì được, nhưng hiếm khi là ý hay.

### 9.2. Nhiều luồng

Dùng `ConcurrentSkipListMap`: cũng luôn sắp xếp, cũng có `floorEntry`, `subMap`, và an toàn khi nhiều luồng cùng sửa.

### 9.3. TreeMap và index của database

Index của MySQL cũng là một cấu trúc **luôn sắp xếp theo khóa**, và vì vậy cũng trả lời nhanh đúng những câu hỏi của bài này: `WHERE price BETWEEN 10 AND 20`, `ORDER BY`, `MIN`, `MAX`. Khác biệt là nó dùng B+ tree, vì phải đọc từ đĩa. Xem [bài chỉ mục](../../database/sql/07-indexes.md#3-b-tree-cấu-trúc-bên-trong-index).

Hiểu `TreeMap` rồi, bạn sẽ thấy dễ hiểu vì sao index kiểu băm không giúp được gì cho `BETWEEN`.

### 9.4. Băm vòng tròn

Có 3 máy chủ lưu dữ liệu, chọn máy bằng `hash % 3`. Thêm máy thứ tư thì công thức thành `hash % 4`, và **hầu hết** dữ liệu phải chuyển chỗ. Cách chữa nổi tiếng là **consistent hashing**: đặt các máy lên một vòng tròn, mỗi khóa thuộc về máy **kế tiếp** theo chiều kim đồng hồ. Vòng tròn đó thường được viết bằng `TreeMap`:

```java
import java.util.Map;
import java.util.TreeMap;

public class Main {
    static String serverFor(TreeMap<Integer, String> ring, int position) {
        Map.Entry<Integer, String> e = ring.ceilingEntry(position);
        return (e != null ? e : ring.firstEntry()).getValue();     // hết vòng thì quay lại đầu
    }

    public static void main(String[] args) {
        TreeMap<Integer, String> ring = new TreeMap<>(Map.of(10, "S1", 40, "S2", 75, "S3"));
        int[] keys = {5, 20, 50, 60, 90};
        for (int k : keys) {
            System.out.print(k + ":" + serverFor(ring, k) + " ");
        }
        ring.put(55, "S4");
        System.out.println();
        for (int k : keys) {
            System.out.print(k + ":" + serverFor(ring, k) + " ");
        }
        System.out.println();
    }
}
```

**Kết quả:**

```text
5:S1 20:S2 50:S3 60:S3 90:S1 
5:S1 20:S2 50:S4 60:S3 90:S1
```

Thêm `S4` mà chỉ đúng một khóa phải chuyển nhà. Vị trí ở đây viết tay cho dễ thấy, ngoài đời thì tính bằng hàm băm.

---

## 10. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 10.1. Khóa là chuỗi số

```java
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        TreeMap<String, String> rooms = new TreeMap<>(Map.of("2", "b", "10", "j", "1", "a"));
        System.out.println(rooms.keySet() + " " + rooms.higherKey("1"));
    }
}
```

**Kết quả:**

```text
[1, 10, 2] 10
```

Chuỗi so theo từng ký tự, nên `"10"` đứng trước `"2"`. Muốn theo số thì dùng khóa `Integer`.

### 10.2. Khung nhìn từ chối

```java
import java.util.Map;
import java.util.SortedMap;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        TreeMap<Integer, String> m = new TreeMap<>(Map.of(1, "a", 5, "e", 9, "i"));
        SortedMap<Integer, String> low = m.headMap(6);
        m.put(3, "c");
        System.out.println(low);
        try {
            low.put(8, "h");
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
        System.out.println(low.get(9) + " " + m.get(9));
    }
}
```

**Kết quả:**

```text
{1=a, 3=c, 5=e}
key out of range
null i
```

Khung nhìn thấy cặp mới trong khoảng của nó, từ chối khóa ngoài khoảng, và coi như không biết gì về khóa 9.

### 10.3. Bằng nhau không?

```java
import java.util.HashMap;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> tree = new TreeMap<>(String.CASE_INSENSITIVE_ORDER);
        tree.put("A", 1);
        Map<String, Integer> hash = new HashMap<>();
        hash.put("a", 1);
        System.out.println(tree.equals(hash) + " " + hash.equals(tree));
    }
}
```

**Kết quả:**

```text
false true
```

`equals` duyệt các cặp **của mình** rồi gọi `get` **của đối phương**. Hỏi `HashMap` có `"A"` không thì không có. Hỏi `TreeMap` không phân biệt hoa thường có `"a"` không thì lại có. Kết quả là phép so sánh mất tính đối xứng. Bài học: `Comparator` nên thống nhất với `equals`.

---

## 11. Ví dụ tổng hợp: sổ chi tiêu

**Yêu cầu:**

- Ghi từng khoản chi theo ngày. Một ngày có thể có nhiều khoản.
- Tổng chi trong một khoảng ngày bất kỳ, tổng theo từng tháng.
- Trước một ngày cho trước, lần gần nhất có chi tiêu là khi nào.
- Tìm những ngày tiêu vượt hạn mức.
- Xóa dữ liệu cũ hơn một mốc.

```java
import java.time.LocalDate;
import java.time.YearMonth;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

record Expense(String what, int amount) { }

class ExpenseBook {
    private final TreeMap<LocalDate, List<Expense>> days = new TreeMap<>();

    void add(String date, String what, int amount) {
        days.computeIfAbsent(LocalDate.parse(date), d -> new ArrayList<>()).add(new Expense(what, amount));
    }

    private static int sum(List<Expense> list) {
        int total = 0;
        for (Expense e : list) {
            total += e.amount();
        }
        return total;
    }

    int total(LocalDate from, LocalDate to) {                              // gồm cả hai đầu
        int total = 0;
        for (List<Expense> list : days.subMap(from, true, to, true).values()) {
            total += sum(list);
        }
        return total;
    }

    Map<YearMonth, Integer> byMonth() {
        Map<YearMonth, Integer> result = new TreeMap<>();
        days.forEach((day, list) -> result.merge(YearMonth.from(day), sum(list), Integer::sum));
        return result;
    }

    LocalDate lastSpendingBefore(LocalDate day) {
        return days.lowerKey(day);                                         // nhỏ hơn hẳn
    }

    List<LocalDate> daysOver(int limit) {
        List<LocalDate> result = new ArrayList<>();
        days.forEach((day, list) -> {
            if (sum(list) > limit) {
                result.add(day);
            }
        });
        return result;                                                     // đã theo thứ tự ngày
    }

    int forgetBefore(LocalDate day) {
        Map<LocalDate, List<Expense>> old = days.headMap(day);             // khung nhìn
        int count = old.size();
        old.clear();                                                       // xóa thật trong sổ
        return count;
    }
}

public class Main {
    public static void main(String[] args) {
        ExpenseBook book = new ExpenseBook();                              // nghìn đồng
        book.add("2026-03-02", "rice", 45);
        book.add("2026-02-10", "books", 320);
        book.add("2026-03-02", "coffee", 30);
        book.add("2026-03-15", "shoes", 650);
        book.add("2026-01-05", "bus card", 200);

        System.out.println("1 to 14 March: " + book.total(LocalDate.of(2026, 3, 1), LocalDate.of(2026, 3, 14)));
        System.out.println("by month:      " + book.byMonth());
        System.out.println("before 15/3:   " + book.lastSpendingBefore(LocalDate.of(2026, 3, 15)));
        System.out.println("over 300k:     " + book.daysOver(300));
        System.out.println("forgot " + book.forgetBefore(LocalDate.of(2026, 2, 1)) + " day, left " + book.byMonth());
    }
}
```

**Kết quả:**

```text
1 to 14 March: 75
by month:      {2026-01=200, 2026-02=320, 2026-03=725}
before 15/3:   2026-03-02
over 300k:     [2026-02-10, 2026-03-15]
forgot 1 day, left {2026-02=320, 2026-03=725}
```

![Sổ chi tiêu trên trục ngày: tổng theo khoảng dùng subMap, lần chi gần nhất dùng lowerKey, xóa cũ dùng headMap clear](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/16-expense.png)

**Nhìn lại:**

- Ghi lung tung thứ tự ngày mà mọi báo cáo vẫn theo thời gian, vì khóa `LocalDate` là `Comparable`.
- Tính tổng một khoảng chỉ đụng tới những ngày trong khoảng, sổ có mười năm dữ liệu cũng nhanh như nhau.
- `headMap(...).clear()` xóa cả một đoạn bằng một câu lệnh, nhờ khung nhìn.
- Giá trị là `List`, nên một ngày nhiều khoản không ghi đè lên nhau. Đây lại là mẫu **gom nhóm** của [bài 13](./13-map.md#52-gom-nhóm).

**Tự thử thêm:** tìm 7 ngày liên tiếp tiêu nhiều nhất. Gợi ý: kết hợp `subMap` với cửa sổ trượt.

---

## 12. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `Comparator` so ra 0 với hai khóa khác nhau | Giá trị bị ghi đè, dữ liệu **sai**. Thêm `thenComparing` |
| 2 | Tưởng `TreeMap` xếp được theo giá trị | Không thể. Đổ ra `List` rồi sắp xếp |
| 3 | Dùng `floorEntry(k).getValue()` mà không kiểm tra `null` | `NullPointerException` khi `k` nhỏ hơn mọi khóa |
| 4 | Viết `Comparator` dựa vào giá trị trong chính `Map` | Đổi giá trị là cây hỏng, tra không ra |
| 5 | Khóa là chuỗi số | `"10"` đứng trước `"2"` |
| 6 | Tưởng `subMap(a, b)` gồm cả `b` | Không. Dùng `subMap(a, true, b, true)` |
| 7 | Gọi `setValue` trên cặp lấy từ `firstEntry()` | `UnsupportedOperationException`. Dùng `put` |
| 8 | Khóa không `Comparable`, không đưa `Comparator` | `ClassCastException` |
| 9 | Dùng `TreeMap` chỉ để tra đúng khóa | Chậm hơn `HashMap` khoảng 20 lần mà không được gì |
| 10 | Khai báo kiểu `Map` rồi gọi `floorEntry` | Lỗi biên dịch. Khai báo `TreeMap` hoặc `NavigableMap` |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - `TreeMap` giữ **khóa luôn sắp xếp**, mọi thao tác chính là `O(log n)`.
> - Tra gần nhất: `floorEntry` (không quá), `ceilingEntry` (không dưới), `lowerEntry`, `higherEntry`.
> - Lấy khoảng: `headMap`, `tailMap`, `subMap`. Là **khung nhìn**, lấy đầu trái, bỏ đầu phải.
> - Khóa trùng là khi **so ra 0**, và khi đó `put` ghi đè giá trị.
> - Bên trong là **cây đỏ đen**. Xóa nút có hai con thì thay bằng **người kế vị**.
> - Tra một khóa chậm hơn `HashMap` khoảng 20 lần, hỏi theo khoảng thì nhanh hơn hàng trăm lần.
> - Hợp với: phí theo bậc, dữ liệu theo thời điểm, báo cáo theo khoảng ngày, đường quét.

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 14.1. Dễ: Đoán kết quả: xếp loại

```java
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        TreeMap<Integer, String> grades = new TreeMap<>();
        grades.put(0, "Fail");
        grades.put(50, "Pass");
        grades.put(80, "Good");

        System.out.println(grades.floorEntry(79).getValue());
        System.out.println(grades.floorEntry(80).getValue());
        System.out.println(grades.ceilingKey(81));
        System.out.println(grades.firstKey() + " " + grades.lastEntry());
        System.out.println(grades.headMap(50, true));
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`floorEntry` tìm khóa lớn nhất mà **không vượt quá** số đưa vào. Không có khóa nào thỏa thì trả về `null`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
Pass
Good
null
0 80=Good
{0=Fail, 50=Pass}
```

Nhờ có mốc 0 nên `floorEntry` luôn tìm thấy với điểm không âm. Thiếu mốc đó thì điểm 20 cho `null`, và `.getValue()` ném `NullPointerException`.

</details>

### 14.2. Vừa: Chuyến xe kế tiếp

Bến xe có lịch chạy: 06:00 đi Vũng Tàu, 08:30 đi Đà Lạt, 13:15 đi Cần Thơ. Khách tới lúc nào thì đi chuyến **gần nhất chưa khởi hành** (đúng giờ vẫn kịp). Hết chuyến thì chờ chuyến đầu tiên ngày mai.

**Kết quả cần in ra** cho khách tới lúc 08:30, 09:00, 20:00:

```text
08:30 -> 08:30 Da Lat
09:00 -> 13:15 Can Tho
20:00 -> 06:00 Vung Tau (tomorrow)
```

<details>
<summary><b>Gợi ý</b></summary>

Dùng `LocalTime` làm khóa, nó so sánh được sẵn. `ceilingEntry` cho chuyến kế tiếp. Trả về `null` thì lấy `firstEntry()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.LocalTime;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        TreeMap<LocalTime, String> buses = new TreeMap<>();
        buses.put(LocalTime.of(13, 15), "Can Tho");
        buses.put(LocalTime.of(6, 0), "Vung Tau");
        buses.put(LocalTime.of(8, 30), "Da Lat");

        for (String text : List.of("08:30", "09:00", "20:00")) {
            Map.Entry<LocalTime, String> next = buses.ceilingEntry(LocalTime.parse(text));
            boolean tomorrow = next == null;
            if (tomorrow) {
                next = buses.firstEntry();
            }
            System.out.println(text + " -> " + next.getKey() + " " + next.getValue() + (tomorrow ? " (tomorrow)" : ""));
        }
    }
}
```

"Hết thì quay lại đầu" là mẫu rất hay gặp, cũng chính là cách băm vòng tròn chọn máy chủ ([mục 9](#9-những-chi-tiết-hay-bị-hỏi)).

</details>

### 14.3. Khó: Gộp các khoảng nghỉ phép

Mỗi đơn nghỉ là một khoảng ngày `[from, to]`. Các khoảng chồng hoặc chạm nhau phải gộp lại thành một. Dùng `TreeMap` với khóa là ngày bắt đầu, giá trị là ngày kết thúc, và xử lý từng đơn **ngay khi nó tới**.

**Kết quả cần in ra** khi các đơn tới lần lượt là `[1, 3]`, `[8, 10]`, `[2, 6]`, `[6, 8]`:

```text
{1=3}
{1=3, 8=10}
{1=6, 8=10}
{1=10}
```

<details>
<summary><b>Gợi ý</b></summary>

Với đơn mới `[from, to]`: hỏi `floorEntry(to)`, tức khoảng bắt đầu muộn nhất mà không sau `to`. Nếu khoảng đó kết thúc từ `from` trở đi thì hai khoảng chạm nhau: xóa nó, nới đơn mới ra, rồi hỏi lại.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Map;
import java.util.TreeMap;

public class Main {
    static TreeMap<Integer, Integer> days = new TreeMap<>();

    static void add(int from, int to) {
        Map.Entry<Integer, Integer> near = days.floorEntry(to);
        while (near != null && near.getValue() >= from) {
            days.remove(near.getKey());
            from = Math.min(from, near.getKey());
            to = Math.max(to, near.getValue());
            near = days.floorEntry(to);
        }
        days.put(from, to);
        System.out.println(days);
    }

    public static void main(String[] args) {
        add(1, 3);
        add(8, 10);
        add(2, 6);
        add(6, 8);
    }
}
```

Đơn cuối `[6, 8]` là chiếc cầu nối hai khoảng, nên vòng lặp chạy hai lần. Vì sao phải lưu `near` ra biến rồi mới xóa? Vì `floorEntry` trả về một bản chụp, xóa khóa khỏi cây rồi vẫn đọc được `near.getValue()`.

</details>

---

## 15. Câu hỏi ôn tập

### Cơ bản

<details>
<summary><b>Câu 1:</b> <code>TreeMap</code> sắp xếp theo khóa hay theo giá trị?</summary>

Theo khóa. Không thể xếp theo giá trị. Cần xếp theo giá trị thì đổ `entrySet()` ra một `List` rồi sắp bằng `Map.Entry.comparingByValue()`.

</details>

<details>
<summary><b>Câu 2:</b> Khóa của <code>TreeMap</code> cần điều kiện gì?</summary>

Cài đặt `Comparable`, hoặc `TreeMap` được tạo với một `Comparator`.

</details>

<details>
<summary><b>Câu 3:</b> Tốc độ của <code>get</code> và <code>put</code>?</summary>

`O(log n)`. Một triệu cặp thì khoảng 20 tới 40 lần so sánh. `HashMap` nhanh hơn, đổi lại không có thứ tự.

</details>

<details>
<summary><b>Câu 4:</b> Khóa <code>null</code> có được không? Giá trị <code>null</code> thì sao?</summary>

Khóa `null` không được với thứ tự tự nhiên. Giá trị `null` thì được.

</details>

<details>
<summary><b>Câu 5:</b> <code>TreeSet</code> và <code>TreeMap</code> có quan hệ gì?</summary>

`TreeSet` bọc một `TreeMap` bên trong, phần tử là khóa. Vì vậy hai lớp có cùng tốc độ, cùng yêu cầu về so sánh, và cùng cách nhận ra phần tử trùng.

</details>

### Tra gần nhất

<details>
<summary><b>Câu 6:</b> <code>floorEntry(k)</code> trả về gì?</summary>

Cặp có khóa lớn nhất mà không vượt quá `k`, hoặc `null` nếu không có.

</details>

<details>
<summary><b>Câu 7:</b> <code>ceilingEntry(k)</code> và <code>higherEntry(k)</code> khác nhau thế nào?</summary>

`ceilingEntry` nhận cả khóa bằng `k`. `higherEntry` phải lớn hơn hẳn `k`.

</details>

<details>
<summary><b>Câu 8:</b> <code>firstKey()</code> và <code>firstEntry()</code> khi <code>TreeMap</code> rỗng thì sao?</summary>

`firstKey()` ném `NoSuchElementException`, `firstEntry()` trả về `null`.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao <code>HashMap</code> không trả lời được "khóa gần <code>k</code> nhất"?</summary>

Vì các khóa nằm theo mã băm, không có thứ tự, nên phải duyệt hết.

</details>

<details>
<summary><b>Câu 10:</b> Gọi <code>setValue</code> trên cặp do <code>floorEntry</code> trả về thì sao?</summary>

`UnsupportedOperationException`, vì đó là ảnh chụp. Dùng `put` để sửa.

</details>

### Khoảng

<details>
<summary><b>Câu 11:</b> <code>headMap(k)</code> có gồm <code>k</code> không? <code>tailMap(k)</code> thì sao?</summary>

`headMap(k)` không gồm `k`, `tailMap(k)` có gồm `k`. Vẫn là quy tắc lấy đầu bỏ cuối, nên `headMap(k)` và `tailMap(k)` ghép lại vừa đủ cả bảng, không sót và không trùng.

</details>

<details>
<summary><b>Câu 12:</b> Lấy khoảng gồm cả hai đầu thế nào?</summary>

`subMap(a, true, b, true)`. Bản hai tham số `subMap(a, b)` thì không gồm `b`. Hay quên điều này khi lấy đơn hàng "từ ngày 1 tới hết ngày 31".

</details>

<details>
<summary><b>Câu 13:</b> <code>map.headMap(k).clear()</code> làm gì?</summary>

Xóa khỏi bảng gốc mọi cặp có khóa nhỏ hơn `k`, vì đó là khung nhìn.

</details>

<details>
<summary><b>Câu 14:</b> Thêm khóa nằm ngoài khoảng vào khung nhìn thì sao?</summary>

`IllegalArgumentException`. Lời nhắn là `key out of range`. Khung nhìn chỉ quản lý đúng khoảng của nó.

</details>

### Khóa trùng

<details>
<summary><b>Câu 15:</b> <code>TreeMap</code> coi hai khóa là một khi nào?</summary>

Khi `compareTo` hoặc `Comparator` trả về 0. Nó không hỏi `equals`. Vì vậy bộ so sánh phải so đủ những gì làm nên sự khác nhau giữa hai khóa.

</details>

<details>
<summary><b>Câu 16:</b> <code>Comparator</code> chỉ so độ dài chuỗi thì <code>put("An", 90)</code> rồi <code>put("Ha", 55)</code> cho kết quả gì?</summary>

Một cặp duy nhất `An=55`. Giá trị bị thay, khóa cũ được giữ.

</details>

<details>
<summary><b>Câu 17:</b> Làm bảng tra không phân biệt hoa thường thế nào?</summary>

`new TreeMap<>(String.CASE_INSENSITIVE_ORDER)`. Tra `"JAVA"`, `"java"` đều ra cùng một cặp. Khóa được giữ là cách viết của lần `put` đầu tiên.

</details>

### Bên trong

<details>
<summary><b>Câu 18:</b> Bên trong <code>TreeMap</code> là cấu trúc gì?</summary>

Cây đỏ đen, một loại cây tìm kiếm nhị phân tự cân bằng. Mỗi nút giữ khóa, giá trị, nhánh trái, nhánh phải, nút cha và màu.

</details>

<details>
<summary><b>Câu 19:</b> <code>floorEntry</code> đi trong cây thế nào?</summary>

Như lúc tìm. Mỗi lần rẽ phải thì ghi nhớ nút vừa qua làm ứng viên. Hết đường thì ứng viên cuối cùng là đáp án.

</details>

<details>
<summary><b>Câu 20:</b> Xóa một nút trong cây tìm kiếm có mấy trường hợp?</summary>

Ba: không con thì bỏ, một con thì đưa con lên thay, hai con thì thay bằng người kế vị.

</details>

<details>
<summary><b>Câu 21:</b> Người kế vị là nút nào?</summary>

Nút có khóa nhỏ nhất trong nhánh phải. Đi sang phải một bước rồi cứ đi trái mãi là tới. Nó là khóa đứng ngay sau nút cần xóa trong thứ tự tăng dần.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao xóa người kế vị ở chỗ cũ luôn dễ?</summary>

Vì nó không có con trái, nên chỉ rơi vào trường hợp không con hoặc một con.

</details>

### Tốc độ và lựa chọn

<details>
<summary><b>Câu 23:</b> Khi nào <code>TreeMap</code> nhanh hơn <code>HashMap</code>?</summary>

Khi hỏi theo khoảng hoặc tìm khóa gần nhất, vì `HashMap` phải duyệt tất cả.

</details>

<details>
<summary><b>Câu 24:</b> Chỉ cần in ra theo thứ tự khóa một lần ở cuối thì nên làm gì?</summary>

Dùng `HashMap`, tới lúc in thì `new TreeMap<>(map)`. Đếm hay gom nhóm bằng `HashMap` thì nhanh hơn, chỉ trả công sắp xếp đúng một lần lúc cuối.

</details>

<details>
<summary><b>Câu 25:</b> So sánh thứ tự của ba loại <code>Map</code>.</summary>

`HashMap` không hứa thứ tự, `LinkedHashMap` theo lúc thêm hoặc truy cập, `TreeMap` theo khóa.

</details>

<details>
<summary><b>Câu 26:</b> Cần <code>Map</code> sắp xếp cho nhiều luồng thì dùng gì?</summary>

`ConcurrentSkipListMap`. Nó cũng có `floorEntry`, `headMap`, và nhiều luồng đọc ghi cùng lúc được mà không phải khóa cả bảng.

</details>

### Ứng dụng

<details>
<summary><b>Câu 27:</b> Tính phí giao hàng theo bậc bằng <code>TreeMap</code> thế nào?</summary>

Khóa là km bắt đầu của mỗi bậc, giá trị là phí. Tra bằng `floorEntry(km)`.

</details>

<details>
<summary><b>Câu 28:</b> Lưu nhiều phiên bản của một giá trị và hỏi theo thời điểm thì dùng cấu trúc nào?</summary>

`Map<String, TreeMap<Integer, String>>`, hỏi bằng `floorEntry(time)`.

</details>

<details>
<summary><b>Câu 29:</b> Tìm lúc đông khách nhất bằng đường quét thế nào?</summary>

Ghi `+1` ở giờ vào, `-1` ở giờ ra trong một `TreeMap`, duyệt theo thời gian và cộng dồn, nhớ giá trị lớn nhất.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao index của database giúp được <code>BETWEEN</code> còn bảng băm thì không?</summary>

Index dạng cây giữ khóa đã sắp xếp nên đi thẳng tới đầu khoảng rồi đọc tiếp, bảng băm không có thứ tự.

</details>

---

| [« Bài 15: Bảng tra cứu giữ thứ tự (LinkedHashMap)](./15-linked-hash-map.md) | [Về đầu trang](#bài-16-bảng-tra-cứu-sắp-xếp-treemap) | [Bài 17: Con trỏ duyệt (Iterator) »](./17-iterator.md) |
| :--- | :---: | ---: |
