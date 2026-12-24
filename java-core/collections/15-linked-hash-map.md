# Bài 15: Bảng tra cứu giữ thứ tự (LinkedHashMap)

> **Java Core · Collections · Bài 15/17**
>
> `LinkedHashMap` là `HashMap` có thêm một sợi dây xâu các cặp lại theo thứ tự. Chỉ thêm có vậy mà nó làm được hai việc rất đáng giá: cho ra kết quả **lần nào cũng cùng một thứ tự**, và làm **bộ nhớ đệm LRU** chỉ với vài dòng code. "Thiết kế LRU Cache" là một trong những bài phỏng vấn nổi tiếng nhất, và bài này sẽ giải nó bằng cả hai cách: dùng sẵn và tự viết.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt **thứ tự thêm vào** và **thứ tự truy cập**
- [x] Bộ nhớ đệm là gì, LRU là gì, vì sao phải giới hạn
- [x] Viết LRU bằng `removeEldestEntry` trong vài dòng
- [x] Tự viết LRU từ `HashMap` và danh sách liên kết đôi
- [x] Dùng `firstEntry`, `pollFirstEntry`, `putFirst` của Java 21
- [x] Biết khi nào `LinkedHashMap` hợp hơn `HashMap`

**Bản đồ bài học:**

```mermaid
mindmap
  root((LinkedHashMap))
    Cấu tạo
      HashMap
      Sợi dây hai chiều
    Thứ tự thêm
      Mặc định
      Ghi đè không đổi chỗ
    Thứ tự truy cập
      Tham số true
      get dời xuống cuối
    LRU
      removeEldestEntry
      Tự viết
    Java 21
      firstEntry
      putFirst
      reversed
    Ứng dụng
      Bộ nhớ đệm
      Báo cáo ổn định
      Gộp cấu hình
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **chồng sách trên bàn nhỏ**: cuốn vừa đọc đặt lên trên, bàn chật thì cất cuốn dưới cùng. Đó là toàn bộ LRU.
> 2. Khi dạy, mời ba học sinh lên đứng thành hàng làm "bộ nhớ đệm". Gọi tên ai thì người đó chạy xuống cuối hàng. Mời người thứ tư lên thì người đầu hàng phải về chỗ.
> 3. Đi phỏng vấn thì phải viết được [mục 5](#5-tự-viết-lru-bài-phỏng-vấn-kinh-điển) ra giấy, không nhìn tài liệu.

> [!NOTE]
> **Kiến thức cần có trước:** [HashMap](./14-hash-map.md) và [LinkedHashSet](./11-linked-hash-set.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [LinkedHashMap là gì?](#1-linkedhashmap-là-gì)
2. [Hai loại thứ tự](#2-hai-loại-thứ-tự)
3. [Bên trong](#3-bên-trong)
4. [Bộ nhớ đệm LRU](#4-bộ-nhớ-đệm-lru)
5. [Tự viết LRU: bài phỏng vấn kinh điển](#5-tự-viết-lru-bài-phỏng-vấn-kinh-điển)
6. [Những phương thức mới từ Java 21](#6-những-phương-thức-mới-từ-java-21)
7. [Tốc độ](#7-tốc-độ)
8. [Khi nào dùng?](#8-khi-nào-dùng)
9. [Bài toán](#9-bài-toán)
10. [Những chi tiết hay bị hỏi](#10-những-chi-tiết-hay-bị-hỏi)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Ví dụ tổng hợp: bộ nhớ đệm cho trang tin tức](#12-ví-dụ-tổng-hợp-bộ-nhớ-đệm-cho-trang-tin-tức)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Thư viện ở cuối đường, mỗi lần đi lấy một cuốn sách mất mười phút. Bàn học của bạn thì nhỏ, chỉ chồng được **3 cuốn**.

Bạn làm theo một thói quen rất tự nhiên:

- Đọc xong cuốn nào thì đặt nó **lên trên cùng** của chồng.
- Cần một cuốn đang có trên bàn: lấy đọc luôn, rồi lại đặt lên trên cùng.
- Cần một cuốn chưa có mà bàn đã đủ 3: cất cuốn **dưới cùng** về thư viện, vì lâu nhất rồi bạn không đụng tới nó.

Không ai dạy, nhưng bạn vừa phát minh ra **LRU**, viết tắt của *Least Recently Used*: khi chật thì bỏ thứ **lâu chưa dùng nhất**. Trình duyệt, điện thoại, database đều làm đúng như vậy.

![Bàn chỉ để được 3 cuốn: đọc cuốn nào thì đặt lên trên, cần chỗ thì cất cuốn dưới cùng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/15-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Thứ tự thêm vào (insertion order)** | Ai vào trước đứng trước | Hàng người mua vé |
| **Thứ tự truy cập (access order)** | Ai vừa được dùng thì xuống cuối | Chồng sách trên bàn |
| **Bộ nhớ đệm (cache)** | Chỗ cất gần, nhanh, nhưng nhỏ | Chiếc bàn học |
| **Trúng, trượt (hit, miss)** | Có sẵn trong bộ nhớ đệm, hoặc không | Sách có trên bàn, hoặc phải đi thư viện |
| **Tỉ lệ trúng (hit rate)** | Bao nhiêu phần trăm số lần là trúng | Bao nhiêu lần khỏi phải đi bộ |
| **LRU** | Chật thì bỏ thứ lâu chưa dùng nhất | Cất cuốn dưới cùng |
| **FIFO** | Chật thì bỏ thứ vào trước nhất | Cất cuốn mượn về sớm nhất |
| **Hạn dùng (TTL)** | Sau một thời gian thì coi như cũ | Hạn dùng trên hộp sữa |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4.1, 4.2, 8 | Phân biệt hai thứ tự, viết được LRU ngắn |
| **Lần hai** | 3, 5, 6, 7, 9, 12 | Tự viết LRU, dùng trong bài toán thật |
| **Khi ôn phỏng vấn** | 4.3, 10, 11 | Trả lời câu hỏi mở rộng về bộ nhớ đệm |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. LinkedHashMap là gì?

### 1.1. So với HashMap

```java
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {
    static void fill(Map<String, Integer> m) {
        m.put("open the shop", 7);
        m.put("make tea", 8);
        m.put("serve", 9);
        m.put("clean up", 21);
        System.out.println(m.getClass().getSimpleName());
        m.forEach((task, hour) -> System.out.println("  " + hour + "h " + task));
    }

    public static void main(String[] args) {
        fill(new HashMap<>());
        fill(new LinkedHashMap<>());
    }
}
```

**Kết quả:**

```text
HashMap
  7h open the shop
  21h clean up
  9h serve
  8h make tea
LinkedHashMap
  7h open the shop
  8h make tea
  9h serve
  21h clean up
```

![HashMap xáo trộn các việc trong ngày, LinkedHashMap giữ đúng thứ tự đã ghi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/15-vs-hashmap.png)

`LinkedHashMap` **kế thừa** `HashMap`. Mọi thứ của `HashMap` đều dùng được và nhanh như nhau, chỉ thêm lời hứa về thứ tự.

### 1.2. Đặc điểm

| Đặc điểm | |
| :--- | :--- |
| Thứ tự | Lúc thêm vào (mặc định), hoặc lúc truy cập |
| `get`, `put`, `remove` | `O(1)` trung bình |
| `null` | Như `HashMap`: một khóa `null`, giá trị `null` tùy ý |
| Bộ nhớ mỗi cặp | Khoảng 51 byte, so với 41 byte của `HashMap` |
| An toàn khi nhiều luồng cùng sửa | Không |

Quan hệ giữa các lớp cũng dễ nhớ: `LinkedHashSet` bên trong là một `LinkedHashMap`, giống như `HashSet` bên trong là một `HashMap`.

---

## 2. Hai loại thứ tự

### 2.1. Thứ tự thêm vào

Đây là mặc định. Ghi đè giá trị **không** đổi chỗ, vì khóa đã có mặt từ trước:

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> m = new LinkedHashMap<>();
        m.put("a", 1);
        m.put("b", 2);
        m.put("c", 3);

        m.put("a", 100);                  // ghi đè: a vẫn đứng đầu
        m.get("a");                       // đọc: không ảnh hưởng gì
        System.out.println(m);

        m.remove("a");                    // muốn xuống cuối thì xóa rồi thêm lại
        m.put("a", 100);
        System.out.println(m);
    }
}
```

**Kết quả:**

```text
{a=100, b=2, c=3}
{b=2, c=3, a=100}
```

**Đọc kết quả:** dòng đầu, `a` đổi giá trị thành 100 mà vẫn đứng đầu, vì **chỗ đứng** được xác định từ lần thêm đầu tiên. Dòng sau, `a` bị xóa hẳn nên lúc thêm lại nó là người mới, phải đứng cuối.

### 2.2. Thứ tự truy cập

`LinkedHashMap` có một constructor ba tham số. Tham số cuối là `true` thì mỗi lần **đụng tới** cặp nào, cặp đó dời xuống cuối:

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> m = new LinkedHashMap<>(16, 0.75f, true);   // true: theo thứ tự truy cập
        m.put("a", 1);
        m.put("b", 2);
        m.put("c", 3);
        System.out.println(m);

        m.get("a");
        System.out.println("get a:         " + m);
        m.put("b", 20);
        System.out.println("put b:         " + m);
        m.containsKey("c");
        System.out.println("containsKey c: " + m);
    }
}
```

**Kết quả:**

```text
{a=1, b=2, c=3}
get a:         {b=2, c=3, a=1}
put b:         {c=3, a=1, b=20}
containsKey c: {c=3, a=1, b=20}
```

![Theo thứ tự truy cập: get a thì a xuống cuối, put b thì b xuống cuối, containsKey không đổi gì](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/15-two-orders.png)

| Thao tác | Thứ tự thêm vào | Thứ tự truy cập |
| :--- | :--- | :--- |
| `put` khóa mới | Vào cuối | Vào cuối |
| `put` khóa đã có | Đứng yên | **Xuống cuối** |
| `get`, `getOrDefault` khi có khóa | Đứng yên | **Xuống cuối** |
| `containsKey`, duyệt | Đứng yên | Đứng yên |

Theo thứ tự truy cập, **đầu dây luôn là cặp lâu chưa dùng nhất**. Nói cách khác, nó tự xếp sẵn danh sách "ai nên bị bỏ trước". LRU chỉ còn thiếu một bước: bỏ người đứng đầu khi chật.

> [!NOTE]
> 16 và 0,75 chỉ là giá trị mặc định của số ngăn và load factor. Phải viết ra vì không có constructor nào chỉ nhận riêng `true`.

---

## 3. Bên trong

Mỗi nút của `HashMap` được gắn thêm hai mũi tên:

```java
static class Entry<K, V> extends HashMap.Node<K, V> {
    Entry<K, V> before;      // cặp đứng ngay trước trên dây
    Entry<K, V> after;       // cặp đứng ngay sau trên dây
}
```

![Ngăn dùng để tìm, dây dùng để duyệt, get a thì a được gỡ ra và nối xuống cuối dây](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/15-inside.png)

- **Tìm** thì đi qua ngăn, nhanh như `HashMap`.
- **Duyệt** thì đi theo dây, không phải ngó qua ngăn trống.
- **Dời xuống cuối** là gỡ nút ra khỏi dây rồi nối vào đuôi: vài phép gán, `O(1)`, dù dây dài một triệu nút.

`HashMap` chừa sẵn ba "chỗ móc" là những phương thức rỗng, gọi vào những lúc quan trọng. `LinkedHashMap` chỉ việc ghi đè chúng để chăm sóc sợi dây:

| `HashMap` gọi | Khi nào | `LinkedHashMap` làm gì |
| :--- | :--- | :--- |
| `afterNodeInsertion` | Vừa thêm cặp mới | Hỏi xem có nên bỏ người đứng đầu |
| `afterNodeAccess` | Vừa đụng tới một cặp | Dời xuống cuối, nếu theo thứ tự truy cập |
| `afterNodeRemoval` | Vừa xóa | Gỡ khỏi dây |

Đây là ví dụ đẹp về [ghi đè phương thức](../oop/04-method-overriding.md): lớp cha viết khung, lớp con điền vào chỗ trống. Hình vẽ kỹ về ngăn và dây nằm ở [bài 11, mục 3](./11-linked-hash-set.md#3-bên-trong-các-ngăn-và-sợi-dây).

---

## 4. Bộ nhớ đệm LRU

### 4.1. Vì sao cần bộ nhớ đệm, và vì sao phải giới hạn?

Hỏi database một câu mất vài mili giây. Hỏi `Map` mất chưa tới một phần triệu giây. Vậy cứ hỏi xong thì cất câu trả lời vào `Map`, lần sau khỏi hỏi lại. Đó là **bộ nhớ đệm**.

Nhưng dùng `HashMap` thường thì `Map` **chỉ phình ra, không bao giờ co lại**. Chạy vài ngày là hết bộ nhớ. Phải đặt giới hạn, và phải chọn: khi đầy thì bỏ ai?

LRU đặt cược rằng *thứ vừa dùng thì sắp dùng lại, thứ lâu không ai hỏi thì chắc sẽ không ai hỏi nữa*. Với phần lớn dữ liệu thực tế, cược như vậy là khá đúng.

### 4.2. Viết trong vài dòng

Sau mỗi lần thêm, `LinkedHashMap` tự hỏi: *"có nên bỏ cặp đứng đầu không?"*. Câu hỏi đó là phương thức `removeEldestEntry`, mặc định luôn trả lời `false`. Ghi đè nó là xong:

```java
import java.util.LinkedHashMap;
import java.util.Map;

class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    LruCache(int capacity) {
        super(16, 0.75f, true);                    // true: theo thứ tự truy cập
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;                  // quá chỗ thì bỏ người đứng đầu
    }
}

public class Main {
    public static void main(String[] args) {
        LruCache<String, String> desk = new LruCache<>(3);
        desk.put("Java", "red");
        desk.put("SQL", "blue");
        desk.put("Git", "green");
        System.out.println(desk.keySet());

        desk.get("Java");                          // vừa đọc lại Java
        System.out.println("read Java -> " + desk.keySet());

        desk.put("Linux", "black");                // chật: SQL lâu chưa đọc nhất
        System.out.println("add Linux -> " + desk.keySet());
        System.out.println(desk.get("SQL"));
    }
}
```

**Kết quả:**

```text
[Java, SQL, Git]
read Java -> [SQL, Git, Java]
add Linux -> [Git, Java, Linux]
null
```

![Đọc lại Java nên Java xuống cuối, thêm Linux thì SQL đứng đầu bị bỏ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/15-lru.png)

Nếu dùng thứ tự thêm vào (`false`), cuốn bị bỏ sẽ là `Java`, cuốn vào trước nhất, dù bạn vừa mới đọc nó.

> [!IMPORTANT]
> `removeEldestEntry` chỉ **trả lời có hay không**, đừng tự xóa bên trong nó rồi lại trả về `true`. Và đừng nhầm `size() > capacity` thành `size() >= capacity`: viết vậy thì chỉ chứa được `capacity - 1` cặp.

### 4.3. LRU có thật sự tốt hơn FIFO?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Thử mô phỏng: có 1.000 trang, trong đó **một số ít trang rất được ưa chuộng**, và 100.000 lượt xem. So LRU với FIFO (bỏ trang vào trước nhất):

```java
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.Random;

public class Main {
    static double hitRate(boolean accessOrder, int capacity) {
        Map<Integer, Boolean> cache = new LinkedHashMap<>(16, 0.75f, accessOrder) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<Integer, Boolean> eldest) {
                return size() > capacity;
            }
        };
        Random random = new Random(42);
        int hits = 0;
        for (int i = 0; i < 100_000; i++) {
            int page = (int) (1000 * Math.pow(random.nextDouble(), 4));   // số nhỏ hay được xem hơn
            if (cache.get(page) != null) {
                hits++;
            } else {
                cache.put(page, true);
            }
        }
        return hits / 1000.0;
    }

    public static void main(String[] args) {
        for (int capacity : new int[]{50, 100, 200}) {
            System.out.printf("capacity %d: FIFO %.1f%%, LRU %.1f%%%n",
                    capacity, hitRate(false, capacity), hitRate(true, capacity));
        }
    }
}
```

**Kết quả:**

```text
capacity 50: FIFO 30.8%, LRU 34.0%
capacity 100: FIFO 40.0%, LRU 43.6%
capacity 200: FIFO 51.8%, LRU 55.8%
```

![Tỉ lệ trúng của LRU cao hơn FIFO ở cả ba kích thước, và chỉ chứa 10% số trang đã trúng hơn 40%](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/15-hit-rate.png)

Hai điều rút ra:

- LRU hơn FIFO ở cả ba kích thước, chỉ nhờ đổi `false` thành `true`.
- Chỉ cần chứa **10% số trang** mà đã trúng hơn 40% số lượt xem. Đó là lý do bộ nhớ đệm có ở khắp nơi.

LRU cũng có điểm yếu: ai đó quét qua toàn bộ dữ liệu một lượt thì mọi thứ hay dùng bị đẩy ra hết.

---

## 5. Tự viết LRU: bài phỏng vấn kinh điển

**Đề:** thiết kế lớp có `get(key)` và `put(key, value)`, cả hai đều `O(1)`, chứa tối đa `capacity` cặp, đầy thì bỏ cặp lâu chưa dùng nhất.

**Suy nghĩ từng bước, đúng như bạn nên nói với người phỏng vấn:**

1. Tìm theo khóa trong `O(1)` thì cần `HashMap`.
2. Biết ai lâu chưa dùng nhất thì cần **thứ tự**. `HashMap` không có, nên thêm một danh sách.
3. Dời một phần tử **ở giữa** xuống cuối trong `O(1)`: mảng không làm được, danh sách liên kết **đôi** thì làm được, nếu đã cầm sẵn nút trong tay.
4. Cầm sẵn nút bằng cách nào? Cho `HashMap` ánh xạ từ khóa **tới nút**.

![HashMap trỏ từ khóa tới nút, các nút nối đôi giữa hai nút lính canh head và tail](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/15-lru-design.png)

```java
import java.util.HashMap;
import java.util.Map;

class LruCache {
    private static class Node {
        int key;                                   // cần khóa để xóa khỏi Map khi bị bỏ
        int value;
        Node prev;
        Node next;
    }

    private final int capacity;
    private final Map<Integer, Node> index = new HashMap<>();
    private final Node head = new Node();          // lính canh: ngay sau là cặp lâu chưa dùng nhất
    private final Node tail = new Node();          // lính canh: ngay trước là cặp vừa dùng

    LruCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    int get(int key) {
        Node n = index.get(key);
        if (n == null) {
            return -1;
        }
        unlink(n);
        linkLast(n);                               // vừa dùng: xuống cuối
        return n.value;
    }

    void put(int key, int value) {
        Node n = index.get(key);
        if (n != null) {
            n.value = value;
            unlink(n);
            linkLast(n);
            return;
        }
        if (index.size() == capacity) {
            Node oldest = head.next;
            unlink(oldest);
            index.remove(oldest.key);              // phải xóa ở CẢ HAI nơi
        }
        n = new Node();
        n.key = key;
        n.value = value;
        linkLast(n);
        index.put(key, n);
    }

    private void unlink(Node n) {
        n.prev.next = n.next;
        n.next.prev = n.prev;
    }

    private void linkLast(Node n) {
        n.prev = tail.prev;
        n.next = tail;
        tail.prev.next = n;
        tail.prev = n;
    }

    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder("oldest");
        for (Node n = head.next; n != tail; n = n.next) {
            sb.append(" - ").append(n.key).append(":").append(n.value);
        }
        return sb.append(" - newest").toString();
    }
}

public class Main {
    public static void main(String[] args) {
        LruCache cache = new LruCache(2);
        cache.put(1, 10);
        cache.put(2, 20);
        System.out.println(cache.get(1) + "  " + cache);
        cache.put(3, 30);                          // bỏ 2
        System.out.println(cache.get(2) + "  " + cache);
        cache.put(1, 11);
        cache.put(4, 40);                          // bỏ 3
        System.out.println(cache.get(3) + "  " + cache);
    }
}
```

**Kết quả:**

```text
10  oldest - 2:20 - 1:10 - newest
-1  oldest - 1:10 - 3:30 - newest
-1  oldest - 1:11 - 4:40 - newest
```

**Ba chỗ hay sai khi viết trên bảng:**

- Quên xóa khóa khỏi `HashMap` khi bỏ nút khỏi dây. Vì vậy nút phải giữ cả `key`.
- `put` vào khóa đã có mà quên dời xuống cuối.
- Không dùng nút lính canh, rồi rối vì các trường hợp dây rỗng, xóa đầu, xóa cuối. Hai nút giả `head` và `tail` làm biến mất mọi trường hợp đặc biệt.

---

## 6. Những phương thức mới từ Java 21

`LinkedHashMap` là một `SequencedMap`, nên có thêm nhóm phương thức làm việc với hai đầu:

```java
import java.util.LinkedHashMap;

public class Main {
    public static void main(String[] args) {
        LinkedHashMap<String, Integer> m = new LinkedHashMap<>();
        m.put("b", 2);
        m.put("c", 3);
        m.putFirst("a", 1);                          // chèn vào đầu
        m.putLast("b", 20);                          // khóa đã có: dời xuống cuối và ghi đè
        System.out.println(m);

        System.out.println(m.firstEntry() + " " + m.lastEntry());
        System.out.println(m.reversed());            // khung nhìn ngược
        System.out.println(m.pollFirstEntry() + " left, " + m);
    }
}
```

**Kết quả:**

```text
{a=1, c=3, b=20}
a=1 b=20
{b=20, c=3, a=1}
a=1 left, {c=3, b=20}
```

| Phương thức | Làm gì | Khi rỗng |
| :--- | :--- | :--- |
| `firstEntry()`, `lastEntry()` | Xem cặp ở đầu, ở cuối | `null` |
| `pollFirstEntry()`, `pollLastEntry()` | Lấy ra và xóa | `null` |
| `putFirst(k, v)`, `putLast(k, v)` | Đặt vào đầu, vào cuối, **dời** nếu đã có | |
| `reversed()` | Khung nhìn ngược | |

Trước Java 21, muốn lấy cặp đầu thì viết `m.entrySet().iterator().next()`, còn cặp cuối thì phải duyệt hết.

---

## 7. Tốc độ

Đo với 1 triệu cặp trên máy của mình:

| Việc | `HashMap` | `LinkedHashMap` |
| :--- | ---: | ---: |
| `put` 1 triệu cặp | 200 tới 300 ms | 230 tới 770 ms |
| `get` 1 triệu lần | 66 tới 74 ms | 57 tới 101 ms |
| Duyệt `entrySet()` | 159 tới 219 ms | **30 tới 44 ms** |
| Bộ nhớ mỗi cặp | Khoảng 41 byte | Khoảng 51 byte |

![LinkedHashMap thêm hơi chậm hơn, tìm ngang nhau, duyệt nhanh hơn khoảng 4 tới 5 lần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/15-speed.png)

Tìm thì ngang nhau. Duyệt thì `LinkedHashMap` **nhanh hơn rõ rệt**, vì các nút được tạo lần lượt nên thường nằm gần nhau trong bộ nhớ, và dây đi qua đúng theo thứ tự đó. `HashMap` duyệt theo ngăn nên phải nhảy lung tung.

---

## 8. Khi nào dùng?

| Tình huống | Vì sao |
| :--- | :--- |
| Trả kết quả JSON, xuất file, in báo cáo | Người đọc thấy đúng thứ tự bạn đặt |
| Cất kết quả đã sắp xếp theo giá trị | Xem [bài 13, mục 6](./13-map.md#6-sắp-xếp-map-theo-giá-trị) |
| Bộ nhớ đệm nhỏ, một luồng | Chỉ cần vài dòng |
| Viết test so kết quả in ra | Lần nào cũng như nhau |
| Đọc file cấu hình rồi ghi lại | Không xáo trộn các dòng của người dùng |

Không cần gì trong số đó thì `HashMap` gọn hơn. Cần xếp theo **khóa** thì [`TreeMap`](./16-tree-map.md).

---

## 9. Bài toán

### 9.1. Gộp cấu hình nhiều tầng

**Đề:** chương trình có cấu hình mặc định, file cấu hình ghi đè lên mặc định, tham số dòng lệnh ghi đè lên file. In ra cấu hình cuối cùng theo **đúng thứ tự khai báo ban đầu**, kèm nguồn của từng giá trị.

```java
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

record Setting(String value, String from) { }

public class Main {
    static Map<String, String> parse(List<String> lines) {
        Map<String, String> m = new LinkedHashMap<>();
        for (String line : lines) {
            String[] parts = line.split("=", 2);
            m.put(parts[0].trim(), parts[1].trim());
        }
        return m;
    }

    public static void main(String[] args) {
        Map<String, Setting> config = new LinkedHashMap<>();
        Map<String, List<String>> layers = new LinkedHashMap<>();      // thứ tự các tầng cũng quan trọng
        layers.put("default", List.of("host=localhost", "port=8080", "theme=light"));
        layers.put("file", List.of("theme=dark", "port=9000"));
        layers.put("command", List.of("port=3000", "debug=true"));

        layers.forEach((from, lines) ->
                parse(lines).forEach((k, v) -> config.put(k, new Setting(v, from))));
        config.forEach((k, s) -> System.out.println(k + " = " + s.value() + "  (" + s.from() + ")"));
    }
}
```

**Kết quả:**

```text
host = localhost  (default)
port = 3000  (command)
theme = dark  (file)
debug = true  (command)
```

![Ba tầng cấu hình chồng lên nhau: port bị ghi đè hai lần nhưng vẫn đứng ở dòng thứ hai](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/15-config.png)

Tính chất "ghi đè không đổi chỗ" ở mục 2.1, tưởng là chi tiết nhỏ, lại đúng là thứ ta cần ở đây.

### 9.2. Ký tự đầu tiên không lặp, kèm số lần

[Bài 11](./11-linked-hash-set.md#63-ký-tự-đầu-tiên-không-lặp) giải bằng hai `Set`. Dùng `LinkedHashMap` để đếm thì ngắn hơn, vì các chữ giữ nguyên thứ tự xuất hiện:

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<Character, Integer> count = new LinkedHashMap<>();
        for (char c : "swiss watch".toCharArray()) {
            count.merge(c, 1, Integer::sum);
        }
        System.out.println(count);
        for (var e : count.entrySet()) {
            if (e.getValue() == 1) {
                System.out.println("first unique: " + e.getKey());
                break;
            }
        }
    }
}
```

**Kết quả:**

```text
{s=3, w=2, i=1,  =1, a=1, t=1, c=1, h=1}
first unique: i
```

Đếm bằng `HashMap` cũng được, nhưng khi đó phải đi qua chuỗi lần thứ hai để biết chữ nào tới trước.

### 9.3. Chống bấm đúp

**Đề:** khách bấm nút "Thanh toán" hai lần vì mạng chậm. Máy chủ nhận hai yêu cầu cùng mã. Hãy bỏ qua yêu cầu trùng, nhưng **chỉ nhớ một số lượng mã gần đây nhất**, vì không thể nhớ mãi.

```java
import java.util.LinkedHashMap;
import java.util.Map;

class DuplicateFilter {
    private final Map<String, String> recent;             // mã yêu cầu -> kết quả đã trả

    DuplicateFilter(int remember) {
        recent = new LinkedHashMap<>() {                  // thứ tự thêm vào: quên mã CŨ nhất
            @Override
            protected boolean removeEldestEntry(Map.Entry<String, String> eldest) {
                return size() > remember;
            }
        };
    }

    String pay(String requestId, int amount) {
        String done = recent.get(requestId);
        if (done != null) {
            return done + " (repeated, not charged again)";
        }
        String result = "charged " + amount;
        recent.put(requestId, result);
        return result;
    }
}

public class Main {
    public static void main(String[] args) {
        DuplicateFilter shop = new DuplicateFilter(2);
        System.out.println("r1: " + shop.pay("r1", 50));
        System.out.println("r1: " + shop.pay("r1", 50));
        System.out.println("r2: " + shop.pay("r2", 70));
        System.out.println("r3: " + shop.pay("r3", 20));       // quên r1
        System.out.println("r1: " + shop.pay("r1", 50));       // quá lâu, không nhận ra nữa
    }
}
```

**Kết quả:**

```text
r1: charged 50
r1: charged 50 (repeated, not charged again)
r2: charged 70
r3: charged 20
r1: charged 50
```

Dòng cuối cho thấy cái giá của việc giới hạn. Ngoài đời, các cổng thanh toán nhớ mã theo **thời gian**, ví dụ 24 giờ, và lưu trong database.

---

## 10. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 10.1. Vừa duyệt vừa get, theo thứ tự truy cập

```java
import java.util.ConcurrentModificationException;
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> m = new LinkedHashMap<>(16, 0.75f, true);
        m.put("a", 1);
        m.put("b", 2);
        m.put("c", 3);
        try {
            for (String k : m.keySet()) {
                System.out.println(k + " " + m.get(k));       // get làm đổi sợi dây đang đi
            }
        } catch (ConcurrentModificationException e) {
            System.out.println("ConcurrentModificationException");
        }
    }
}
```

**Kết quả:**

```text
a 1
ConcurrentModificationException
```

Theo thứ tự truy cập, `get` là một thao tác **sửa**. Duyệt bằng `entrySet()` hoặc `forEach` thì không bị.

Cùng lý do đó, hai luồng **chỉ đọc** một LRU cũng không an toàn, vì mỗi lần đọc đều sửa sợi dây.

### 10.2. Ngoài LRU còn cách nào?

| Cách bỏ | Bỏ ai | Hợp khi |
| :--- | :--- | :--- |
| **FIFO** | Vào trước nhất | Đơn giản, dữ liệu dùng đều nhau |
| **LRU** | Lâu chưa dùng nhất | Mặc định tốt cho phần lớn trường hợp |
| **LFU** | Ít được dùng nhất | Độ ưa chuộng ổn định, ít thay đổi |
| **TTL** | Quá hạn | Dữ liệu cũ đi theo thời gian, như giá, tỉ giá |

### 10.3. Dự án thật dùng gì?

`LinkedHashMap` đủ cho công cụ nhỏ, một luồng. Ứng dụng web có nhiều luồng thì dùng thư viện **Caffeine** (chạy trong cùng ứng dụng, Spring Boot hỗ trợ sẵn), hoặc **Redis** khi nhiều máy chủ cần dùng chung một bộ nhớ đệm. Cả hai đều có giới hạn số lượng và hạn dùng, cùng những ý tưởng bạn vừa học.

### 10.4. equals có xét thứ tự không?

Không. Hai `LinkedHashMap` cùng các cặp mà khác thứ tự vẫn `equals` nhau, theo luật chung của `Map`.

---

## 11. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 11.1. merge có đổi chỗ không?

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> plain = new LinkedHashMap<>();
        Map<String, Integer> access = new LinkedHashMap<>(16, 0.75f, true);
        for (Map<String, Integer> m : java.util.List.of(plain, access)) {
            m.put("a", 1);
            m.put("b", 1);
            m.merge("a", 1, Integer::sum);
        }
        System.out.println(plain + " " + access);
    }
}
```

**Kết quả:**

```text
{a=2, b=1} {b=1, a=2}
```

`merge` cũng là một lần đụng tới khóa.

### 11.2. Sức chứa bằng 0

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> none = new LinkedHashMap<>() {
            @Override
            protected boolean removeEldestEntry(Map.Entry<String, Integer> eldest) {
                return size() > 0;
            }
        };
        System.out.println(none.put("a", 1) + " " + none.get("a") + " " + none.size());
    }
}
```

**Kết quả:**

```text
null null 0
```

Cặp vừa thêm cũng chính là cặp đứng đầu, nên bị bỏ ngay lập tức.

### 11.3. putAll giữ thứ tự của ai?

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> a = new LinkedHashMap<>();
        a.put("x", 1);
        a.put("y", 2);
        Map<String, Integer> b = new LinkedHashMap<>();
        b.put("z", 9);
        b.put("y", 8);
        b.put("x", 7);
        a.putAll(b);
        System.out.println(a);
    }
}
```

**Kết quả:**

```text
{x=7, y=8, z=9}
```

`x`, `y` đã có nên đứng yên và chỉ đổi giá trị, `z` là khóa mới nên vào cuối.

---

## 12. Ví dụ tổng hợp: bộ nhớ đệm cho trang tin tức

**Yêu cầu:**

- Lấy một bài báo từ database rất chậm, nên cất vào bộ nhớ đệm.
- Chứa tối đa một số bài, đầy thì bỏ bài **lâu chưa ai đọc nhất**.
- Mỗi bài có **hạn dùng**. Quá hạn thì phải lấy lại, vì có thể đã được sửa.
- Báo cáo số lần trúng, trượt, hết hạn, bị bỏ.

```java
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.function.Function;

class NewsCache<K, V> {
    private record Item<V>(V value, long expiresAt) { }

    private final Function<K, V> slowSource;              // hỏi ai khi không có sẵn
    private final long ttl;
    private int hits;
    private int misses;
    private int expired;
    private int evicted;
    private final Map<K, Item<V>> items;

    NewsCache(int capacity, long ttl, Function<K, V> slowSource) {
        this.slowSource = slowSource;
        this.ttl = ttl;
        this.items = new LinkedHashMap<>(16, 0.75f, true) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<K, Item<V>> eldest) {
                boolean full = size() > capacity;
                if (full) {
                    evicted++;
                }
                return full;
            }
        };
    }

    V get(K key, long now) {
        Item<V> item = items.get(key);                    // đụng tới: tự dời xuống cuối
        if (item != null && now < item.expiresAt()) {
            hits++;
            return item.value();
        }
        if (item == null) {
            misses++;
        } else {
            expired++;
        }
        V fresh = slowSource.apply(key);
        items.put(key, new Item<>(fresh, now + ttl));
        return fresh;
    }

    void print() {
        System.out.println("hits " + hits + ", misses " + misses + ", expired " + expired
                + ", evicted " + evicted + ", inside " + items.keySet());
    }
}

public class Main {
    static int queries = 0;

    public static void main(String[] args) {
        NewsCache<String, String> cache = new NewsCache<>(2, 60, id -> {
            queries++;
            return "article " + id + " v" + queries;
        });
        String[] ids = {"A", "B", "A", "C", "A", "B", "A"};
        long[] times = {0, 5, 10, 15, 20, 30, 70};
        for (int i = 0; i < ids.length; i++) {
            System.out.println("t=" + times[i] + " " + ids[i] + ": " + cache.get(ids[i], times[i]));
        }
        cache.print();
        System.out.println("database was asked " + queries + " times for " + ids.length + " reads");
    }
}
```

**Kết quả:**

```text
t=0 A: article A v1
t=5 B: article B v2
t=10 A: article A v1
t=15 C: article C v3
t=20 A: article A v1
t=30 B: article B v4
t=70 A: article A v5
hits 2, misses 4, expired 1, evicted 2, inside [B, A]
database was asked 5 times for 7 reads
```

![Một lần đọc: có và còn hạn thì trả ngay, không có hoặc hết hạn thì hỏi database rồi cất lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/15-news-cache.png)

**Nhìn lại:**

- Lúc `t=15`, thêm `C` thì `B` bị bỏ chứ không phải `A`, vì `A` vừa được đọc lúc `t=10`.
- Lúc `t=70`, `A` vẫn nằm trong bộ nhớ đệm nhưng đã quá hạn (hạn là 60), nên phải lấy bản mới.
- Truyền thời gian vào bằng tham số `now` thay vì gọi đồng hồ bên trong. Nhờ vậy ví dụ chạy lần nào cũng ra cùng kết quả, và viết test được mà không phải chờ 60 giây.
- Nguồn dữ liệu là một `Function` đưa từ ngoài vào, nên lớp này dùng được cho bài báo, người dùng, hay bất cứ thứ gì.

**Tự thử thêm:** thêm phương thức `invalidate(key)` để xóa ngay một bài khi nó vừa được sửa. Đây là phần khó nhất của bộ nhớ đệm ngoài đời thật.

---

## 13. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Làm LRU mà quên tham số `true` | Thành FIFO, bỏ nhầm cặp vừa dùng |
| 2 | `size() >= capacity` trong `removeEldestEntry` | Chứa thiếu một cặp. Dùng `>` |
| 3 | Nghĩ `put` lại sẽ dời khóa xuống cuối | Mặc định thì không. Dùng `putLast`, hoặc thứ tự truy cập |
| 4 | Gọi `get` trong lúc duyệt `keySet()` theo thứ tự truy cập | `ConcurrentModificationException`. Duyệt `entrySet()` |
| 5 | Dùng LRU chung cho nhiều luồng | Hỏng dây, kể cả khi chỉ đọc. Dùng Caffeine |
| 6 | Tự viết LRU mà chỉ xóa nút trên dây | `HashMap` vẫn giữ, bộ nhớ phình mãi |
| 7 | Bộ nhớ đệm không có hạn dùng | Người dùng thấy dữ liệu cũ |
| 8 | Khai báo `Map` rồi gọi `firstEntry()` | Lỗi biên dịch. Khai báo `LinkedHashMap` hoặc `SequencedMap` |
| 9 | Nhầm "giữ thứ tự thêm" với "sắp xếp" | Cần xếp theo khóa thì dùng `TreeMap` |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - `LinkedHashMap` = **`HashMap` + sợi dây hai chiều**. Tìm `O(1)`, duyệt theo thứ tự.
> - Mặc định theo **thứ tự thêm vào**: ghi đè và đọc không đổi chỗ.
> - `new LinkedHashMap<>(16, 0.75f, true)`: theo **thứ tự truy cập**, đụng tới ai thì người đó xuống cuối.
> - **LRU** = thứ tự truy cập + ghi đè `removeEldestEntry` trả về `size() > capacity`.
> - Tự viết LRU: `HashMap` trỏ từ khóa tới nút, danh sách liên kết đôi giữ thứ tự, hai nút lính canh.
> - Java 21: `firstEntry`, `pollFirstEntry`, `putFirst`, `putLast`, `reversed`.
> - Duyệt nhanh hơn `HashMap`, tốn thêm khoảng 10 byte mỗi cặp.
> - Nhiều luồng thì dùng Caffeine hoặc Redis.

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 15.1. Dễ: Đoán kết quả: hai loại thứ tự

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {
    static void test(boolean accessOrder) {
        Map<String, Integer> map = new LinkedHashMap<>(16, 0.75f, accessOrder);
        map.put("a", 1);
        map.put("b", 2);
        map.put("c", 3);
        map.get("a");
        map.put("b", 20);
        map.containsKey("c");
        System.out.println(map);
    }

    public static void main(String[] args) {
        test(false);
        test(true);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`false` là thứ tự thêm vào: ghi đè không đổi chỗ. `true` là thứ tự truy cập: `get` và `put` đưa khóa ra cuối, còn `containsKey` thì không tính là truy cập.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
{a=1, b=20, c=3}
{c=3, a=1, b=20}
```

Ở dòng hai, `a` được đọc rồi `b` được ghi, nên thứ tự từ cũ tới mới là `c`, `a`, `b`. `containsKey("c")` không cứu được `c` khỏi vị trí đầu.

</details>

### 15.2. Vừa: Bỏ ghi chú cũ, giữ ghi chú sửa sau cùng

Ứng dụng ghi chú lưu theo tiêu đề. Khi sửa một ghi chú, nó phải nhảy lên thành **mới nhất**. In danh sách từ mới tới cũ.

**Kết quả cần in ra** khi thêm `shopping`, `work`, `travel`, rồi sửa `shopping`:

```text
shopping: milk, eggs
travel: Da Lat
work: report
```

<details>
<summary><b>Gợi ý</b></summary>

Mặc định `put` một khóa đã có không đổi vị trí. Java 21 có `putLast` để vừa ghi vừa dời ra cuối, và `reversed()` để nhìn từ cuối về đầu.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.LinkedHashMap;

public class Main {
    public static void main(String[] args) {
        LinkedHashMap<String, String> notes = new LinkedHashMap<>();
        notes.putLast("shopping", "milk");
        notes.putLast("work", "report");
        notes.putLast("travel", "Da Lat");
        notes.putLast("shopping", "milk, eggs");

        notes.reversed().forEach((title, text) -> System.out.println(title + ": " + text));
    }
}
```

Trước Java 21 thì viết `notes.remove(title); notes.put(title, text);`. Sao không dùng thứ tự truy cập (`accessOrder = true`)? Vì khi đó chỉ **mở ra đọc** cũng làm ghi chú nhảy chỗ, không đúng yêu cầu.

</details>

### 15.3. Khó: Bộ nhớ đệm biết mình trúng bao nhiêu

Viết `LruCache<K, V>` có giới hạn, kèm phương thức `get(key, loader)`: có sẵn thì trả về và tính là một lần **trúng**, chưa có thì gọi `loader` để lấy, cất vào, tính là một lần **trượt**. In tỉ lệ ở cuối.

**Kết quả cần in ra** với giới hạn 2, đọc lần lượt `a, b, a, c, b`:

```text
load a
load b
load c
load b
[c, b], hits 1, misses 4
```

<details>
<summary><b>Gợi ý</b></summary>

Bên trong là một `LinkedHashMap` thứ tự truy cập, ghi đè `removeEldestEntry`. `loader` có kiểu `Function<K, V>`. Vẽ ra giấy: sau `a, b, a, c` thì ai bị bỏ?

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.function.Function;

class LruCache<K, V> {
    private final Map<K, V> map;
    private int hits;
    private int misses;

    LruCache(int limit) {
        this.map = new LinkedHashMap<>(16, 0.75f, true) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
                return size() > limit;
            }
        };
    }

    V get(K key, Function<K, V> loader) {
        V value = map.get(key);
        if (value != null) {
            hits++;
            return value;
        }
        misses++;
        value = loader.apply(key);
        map.put(key, value);
        return value;
    }

    @Override
    public String toString() {
        return map.keySet() + ", hits " + hits + ", misses " + misses;
    }
}

public class Main {
    public static void main(String[] args) {
        LruCache<String, String> cache = new LruCache<>(2);
        for (String key : new String[] {"a", "b", "a", "c", "b"}) {
            cache.get(key, k -> {
                System.out.println("load " + k);
                return k.toUpperCase();
            });
        }
        System.out.println(cache);
    }
}
```

`b` phải tải hai lần: khi `c` vào, `a` vừa được đọc nên `b` là cái lâu chưa dùng nhất. Lớp này **không** an toàn khi nhiều luồng cùng dùng. Ở đây mình giấu `LinkedHashMap` bên trong thay vì kế thừa nó, nên bên ngoài không thể lách qua bộ đếm.

</details>

---

## 16. Câu hỏi ôn tập

### Cơ bản

<details>
<summary><b>Câu 1:</b> <code>LinkedHashMap</code> khác <code>HashMap</code> ở điểm nào?</summary>

Có thêm sợi dây hai chiều nối các cặp, nên duyệt theo một thứ tự xác định.

</details>

<details>
<summary><b>Câu 2:</b> <code>LinkedHashMap</code> có kế thừa <code>HashMap</code> không?</summary>

Có. Mọi thao tác của `HashMap` đều dùng được với tốc độ tương đương.

</details>

<details>
<summary><b>Câu 3:</b> Có mấy loại thứ tự, mặc định là loại nào?</summary>

Hai: thứ tự thêm vào (mặc định) và thứ tự truy cập. Chọn bằng tham số thứ ba của constructor: `false` là thứ tự thêm, `true` là thứ tự truy cập.

</details>

<details>
<summary><b>Câu 4:</b> <code>put</code> vào khóa đã có thì vị trí đổi không, theo mặc định?</summary>

Không. Chỉ giá trị thay đổi. Muốn nó xuống cuối thì `remove` rồi `put` lại, hoặc dùng `putLast` của Java 21.

</details>

<details>
<summary><b>Câu 5:</b> Tốc độ <code>get</code> và <code>put</code> của <code>LinkedHashMap</code>?</summary>

`O(1)` trung bình, như `HashMap`. Thêm hay xóa chỉ tốn thêm vài phép nối lại dây, không phụ thuộc số phần tử.

</details>

### Thứ tự truy cập

<details>
<summary><b>Câu 6:</b> Bật thứ tự truy cập bằng cách nào?</summary>

`new LinkedHashMap<>(16, 0.75f, true)`. Hai số đầu là sức chứa và load factor mặc định, phải ghi ra vì không có constructor nào chỉ nhận mỗi `true`.

</details>

<details>
<summary><b>Câu 7:</b> Khi đó <code>get(k)</code> làm gì ngoài trả về giá trị?</summary>

Dời cặp đó xuống cuối dây. `put` vào khóa đã có và `getOrDefault` khi tìm thấy khóa cũng dời như vậy.

</details>

<details>
<summary><b>Câu 8:</b> <code>containsKey</code> có làm đổi thứ tự không?</summary>

Không. Nó chỉ hỏi có hay không, không được tính là đã dùng. Duyệt qua `keySet()` hay `entrySet()` cũng vậy.

</details>

<details>
<summary><b>Câu 9:</b> Cặp đứng đầu dây có ý nghĩa gì theo thứ tự truy cập?</summary>

Là cặp lâu chưa được dùng nhất. Vì vậy khi hết chỗ thì bỏ đúng cặp này.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao vừa duyệt <code>keySet()</code> vừa <code>get</code> lại bị <code>ConcurrentModificationException</code>?</summary>

Vì `get` dời cặp xuống cuối, tức là sửa sợi dây đang được duyệt.

</details>

### Bộ nhớ đệm và LRU

<details>
<summary><b>Câu 11:</b> Bộ nhớ đệm giải quyết vấn đề gì?</summary>

Tránh lặp lại việc chậm, như hỏi database, bằng cách cất kết quả ở nơi lấy nhanh.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao không dùng <code>HashMap</code> thường làm bộ nhớ đệm?</summary>

Vì nó chỉ phình ra, không tự bỏ bớt, cuối cùng hết bộ nhớ. Chương trình chạy êm vài ngày rồi chết với `OutOfMemoryError`. Bộ nhớ đệm phải có giới hạn số cặp hoặc hạn dùng.

</details>

<details>
<summary><b>Câu 13:</b> LRU là gì?</summary>

Least Recently Used: khi đầy thì bỏ thứ lâu chưa dùng nhất. Ý tưởng: thứ vừa dùng thì khả năng cao sẽ được dùng lại sớm, thứ lâu không ai hỏi tới thì có thể bỏ.

</details>

<details>
<summary><b>Câu 14:</b> <code>removeEldestEntry</code> được gọi khi nào, trả về gì?</summary>

Sau mỗi lần thêm cặp mới. Trả về `true` thì cặp đứng đầu bị xóa. Mặc định trả về `false`.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao điều kiện là <code>size() &gt; capacity</code> mà không phải <code>&gt;=</code>?</summary>

Vì được hỏi sau khi đã thêm. Dùng `>=` thì chỉ chứa được `capacity - 1` cặp.

</details>

<details>
<summary><b>Câu 16:</b> Quên tham số <code>true</code> thì bộ nhớ đệm thành loại gì?</summary>

FIFO: bỏ cặp vào trước nhất, dù nó vừa được dùng. Chương trình vẫn chạy và vẫn giới hạn đúng số cặp, nên lỗi này rất khó thấy. Chỉ có tỉ lệ trúng là thấp đi.

</details>

<details>
<summary><b>Câu 17:</b> Tỉ lệ trúng là gì?</summary>

Phần trăm số lần tìm thấy sẵn trong bộ nhớ đệm trên tổng số lần hỏi.

</details>

### Tự viết LRU

<details>
<summary><b>Câu 18:</b> Tự viết LRU cần hai cấu trúc nào?</summary>

`HashMap` để tìm trong `O(1)`, và danh sách liên kết đôi để giữ thứ tự.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao phải là danh sách liên kết đôi, không phải đơn?</summary>

Để gỡ một nút ở giữa trong `O(1)`, cần biết cả nút trước lẫn nút sau.

</details>

<details>
<summary><b>Câu 20:</b> Giá trị của <code>HashMap</code> trong LRU tự viết là gì?</summary>

Tham chiếu tới nút trên dây, để dời nút mà không phải đi tìm.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao nút phải giữ cả khóa?</summary>

Để khi bỏ nút khỏi dây còn biết xóa khóa nào trong `HashMap`.

</details>

<details>
<summary><b>Câu 22:</b> Nút lính canh có ích gì?</summary>

Dây không bao giờ rỗng thật sự, nên không phải viết riêng trường hợp xóa đầu, xóa cuối.

</details>

### Java 21 và tốc độ

<details>
<summary><b>Câu 23:</b> Lấy và xóa cặp đầu tiên trong Java 21 thế nào?</summary>

`pollFirstEntry()`. Nó trả về cặp vừa lấy ra, hoặc `null` khi rỗng. Chỉ xem mà không xóa thì dùng `firstEntry()`.

</details>

<details>
<summary><b>Câu 24:</b> <code>putLast</code> với khóa đã có làm gì?</summary>

Ghi đè giá trị và dời khóa xuống cuối. Còn `putFirst` thì dời lên đầu. Chúng dời chỗ ngay cả khi đang dùng thứ tự thêm vào, khác với `put`.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao duyệt <code>LinkedHashMap</code> thường nhanh hơn <code>HashMap</code>?</summary>

Vì đi thẳng theo dây, không phải ngó qua ngăn trống, và các nút thường nằm gần nhau trong bộ nhớ.

</details>

<details>
<summary><b>Câu 26:</b> <code>LinkedHashMap</code> tốn thêm bộ nhớ vì sao?</summary>

Mỗi nút có thêm hai tham chiếu `before` và `after`. Mỗi cặp thêm khoảng 8 byte trên cấu hình thường gặp. Với vài nghìn cặp thì không đáng kể.

</details>

### Ứng dụng

<details>
<summary><b>Câu 27:</b> Gộp cấu hình nhiều tầng bằng <code>LinkedHashMap</code> có lợi gì?</summary>

Tầng sau ghi đè giá trị mà không làm xáo trộn thứ tự khai báo ban đầu.

</details>

<details>
<summary><b>Câu 28:</b> Hai luồng chỉ đọc một LRU dựa trên <code>LinkedHashMap</code> có an toàn không?</summary>

Không, vì mỗi lần đọc đều sửa sợi dây. Ở chế độ thứ tự truy cập, `get` là một thao tác ghi. Phải khóa cả khi đọc, hoặc dùng thư viện như Caffeine.

</details>

<details>
<summary><b>Câu 29:</b> Hạn dùng (TTL) giải quyết vấn đề gì mà LRU không giải quyết?</summary>

Dữ liệu cũ. Một cặp được dùng liên tục sẽ không bao giờ bị LRU bỏ, dù nội dung đã lỗi thời.

</details>

<details>
<summary><b>Câu 30:</b> Ứng dụng web nhiều luồng nên dùng gì làm bộ nhớ đệm?</summary>

Thư viện Caffeine, hoặc Redis khi nhiều máy chủ dùng chung. Caffeine lo sẵn nhiều luồng, hạn dùng, giới hạn số cặp và đo tỉ lệ trúng. Tự viết LRU là để hiểu và để trả lời phỏng vấn.

</details>

---

| [« Bài 14: Bảng tra cứu băm (HashMap)](./14-hash-map.md) | [Về đầu trang](#bài-15-bảng-tra-cứu-giữ-thứ-tự-linkedhashmap) | [Bài 16: Bảng tra cứu sắp xếp (TreeMap) »](./16-tree-map.md) |
| :--- | :---: | ---: |
