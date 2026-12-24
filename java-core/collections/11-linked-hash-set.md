# Bài 11: Tập hợp giữ thứ tự (LinkedHashSet)

> **Java Core · Collections · Bài 11/17**
>
> `HashSet` nhanh nhưng quên thứ tự. `ArrayList` nhớ thứ tự nhưng tìm chậm và cho trùng. `LinkedHashSet` lấy điểm mạnh của cả hai: **không trùng, tìm nhanh, và nhớ đúng thứ tự thêm vào**. Bí quyết nằm ngay ở chữ *Linked*: một sợi dây xâu các phần tử lại với nhau. Bài này ngắn hơn, vì bạn đã biết hết các mảnh ghép, giờ chỉ xem chúng được lắp vào nhau ra sao.

**Sau bài này bạn sẽ nắm được:**

- [x] `LinkedHashSet` khác `HashSet` ở đâu, và giống ở đâu
- [x] Thêm lại phần tử đã có thì vị trí có đổi không
- [x] Các thao tác đầu, cuối mới từ Java 21
- [x] Hai cấu trúc sống chung trong một lớp: các ngăn và sợi dây
- [x] Vì sao duyệt `LinkedHashSet` có khi nhanh hơn `HashSet` hàng nghìn lần
- [x] Khi nào nên dùng, qua bốn bài toán thực tế

**Bản đồ bài học:**

```mermaid
mindmap
  root((LinkedHashSet))
    Đặc điểm
      Không trùng
      Nhớ thứ tự thêm
      Tìm nhanh
    Vị trí
      Thêm lại thì đứng yên
      Muốn dời thì xóa rồi thêm
    Java 21
      getFirst
      getLast
      reversed
    Bên trong
      Các ngăn
      Sợi dây hai chiều
    Dùng khi
      Bỏ trùng giữ thứ tự
      Mục xem gần đây
      Kết quả ổn định
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ công thức: **`LinkedHashSet` = `HashSet` + một sợi dây**. Ngăn để tìm, dây để duyệt.
> 2. Khi dạy, cho học sinh đứng vào các ngăn như ở [bài 10](./10-hash-set.md), rồi đưa thêm một sợi dây cho cả lớp cùng cầm **theo thứ tự bước vào phòng**. Hỏi "ai vào thứ ba?", chỉ cần lần theo dây.
> 3. Nếu dạy trong thời gian ngắn, hãy tập trung vào [mục 2.1](#21-thêm-lại-phần-tử-đã-có) và [mục 6](#6-bốn-bài-toán-thực-tế).

> [!NOTE]
> **Kiến thức cần có trước:** [HashSet](./10-hash-set.md) và phần nút của [LinkedList](./04-linked-list.md#3-bên-trong-linkedlist-có-gì).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [LinkedHashSet là gì?](#1-linkedhashset-là-gì)
2. [Các thao tác](#2-các-thao-tác)
3. [Bên trong: các ngăn và sợi dây](#3-bên-trong-các-ngăn-và-sợi-dây)
4. [Tốc độ](#4-tốc-độ)
5. [Khi nào dùng LinkedHashSet?](#5-khi-nào-dùng-linkedhashset)
6. [Bốn bài toán thực tế](#6-bốn-bài-toán-thực-tế)
7. [So sánh ba loại Set](#7-so-sánh-ba-loại-set)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Ví dụ tổng hợp: danh sách phát không lặp](#9-ví-dụ-tổng-hợp-danh-sách-phát-không-lặp)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Buổi hội thảo có bàn ký tên ở cửa. Quy định: **mỗi người ký một lần**. Ai quay lại sau giờ nghỉ mà đòi ký nữa, cô lễ tân nói "anh có tên rồi ạ", và tên anh vẫn nằm ở **dòng cũ**.

Cuối buổi, ban tổ chức cần hai việc:

- Kiểm tra nhanh *"anh Minh có tới không?"* giữa 500 cái tên.
- Tặng quà cho **10 người tới sớm nhất**.

Việc đầu cần tìm nhanh, việc sau cần đúng thứ tự tới. `HashSet` làm được việc đầu nhưng quên mất ai tới trước. `ArrayList` làm được việc sau nhưng phải dò từng tên. `LinkedHashSet` làm được cả hai.

![Sổ ký tên: mỗi người một dòng, ký lại không được thêm, thứ tự là thứ tự tới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/11-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Thứ tự thêm vào (insertion order)** | Ai thêm trước đứng trước | Thứ tự các dòng trong sổ ký tên |
| **Sợi dây (linked list)** | Các phần tử chỉ tới nhau, trước và sau | Xâu hạt cườm |
| **`before`, `after`** | Hai tham chiếu tạo nên sợi dây | Hai tay cầm dây của mỗi người |
| **Duyệt theo dây** | Đi từ đầu dây tới cuối dây, bỏ qua các ngăn | Đọc sổ từ trên xuống |
| **Kết quả ổn định** | Chạy bao nhiêu lần cũng ra một thứ tự | Danh sách in ra lần nào cũng như nhau |
| **SequencedSet** | Interface mới của Java 21 cho `Set` có thứ tự | Sổ có trang đầu và trang cuối |

### Nên đọc mục nào trước?

Bài này ngắn, có thể đọc trong một buổi, nhưng vẫn nên chia ra:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 5, 6.1, 6.2 | Dùng đúng `LinkedHashSet` |
| **Lần hai** | 3, 4, 6.3, 6.4, 7, 9 | Hiểu sợi dây bên trong, tự viết được |
| **Khi ôn phỏng vấn** | 8 | Trả lời câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. LinkedHashSet là gì?

### 1.1. So với HashSet

```java
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.Set;

public class Main {
    static void signIn(String title, Set<String> book) {
        for (String name : new String[]{"Hoa", "Minh", "An", "Hoa", "Lan"}) {
            book.add(name);
        }
        System.out.println(title + book);
    }

    public static void main(String[] args) {
        signIn("HashSet:       ", new HashSet<>());
        signIn("LinkedHashSet: ", new LinkedHashSet<>());
    }
}
```

**Kết quả:**

```text
HashSet:       [Minh, Lan, Hoa, An]
LinkedHashSet: [Hoa, Minh, An, Lan]
```

![HashSet in theo thứ tự ngăn, LinkedHashSet in theo thứ tự ký tên](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/11-vs-hashset.png)

Cả hai đều bỏ chữ ký thứ hai của `Hoa`. Chỉ `LinkedHashSet` nhớ `Hoa` là người ký đầu tiên.

### 1.2. Đặc điểm

| Đặc điểm | |
| :--- | :--- |
| Phần tử trùng | Không |
| Thứ tự | Đúng thứ tự thêm vào, và **được hứa** |
| `add`, `contains`, `remove` | `O(1)` trung bình |
| `null` | Được một |
| Lấy theo chỉ số | Không có |
| Phần tử cần có | `equals` và `hashCode` đúng, như `HashSet` |
| An toàn khi nhiều luồng cùng sửa | Không |

### 1.3. Quan hệ với các lớp khác

`LinkedHashSet` **kế thừa** `HashSet` và chỉ đổi phần bên trong: thay `HashMap` bằng `LinkedHashMap`. Vì vậy mọi điều bạn đã học về ngăn, load factor, chia lại ngăn ở [bài 10](./10-hash-set.md) vẫn đúng y nguyên. Nó còn tương thích về kiểu: chỗ nào nhận `HashSet` thì cũng nhận `LinkedHashSet`.

---

## 2. Các thao tác

Mọi thao tác của [Set](./09-set.md#2-các-thao-tác) đều dùng như cũ. Phần này chỉ nói những gì **liên quan tới thứ tự**.

### 2.1. Thêm lại phần tử đã có

```java
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<String> book = new LinkedHashSet<>(List.of("An", "Binh", "Chi"));

        System.out.println(book.add("An") + " " + book);     // đã có: đứng yên

        book.remove("An");                                   // muốn xuống cuối thì
        book.add("An");                                      // xóa rồi thêm lại
        System.out.println(book);
    }
}
```

**Kết quả:**

```text
false [An, Binh, Chi]
[Binh, Chi, An]
```

![Thêm lại An thì vị trí không đổi, xóa rồi thêm lại thì An xuống cuối](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/11-reinsert.png)

> [!IMPORTANT]
> Thêm lại phần tử đã có **không** đổi vị trí của nó. Đây là câu hay bị hỏi, và cũng là chỗ hay viết sai khi làm chức năng "mục xem gần đây".

### 2.2. Đầu và cuối, từ Java 21

```java
import java.util.LinkedHashSet;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        LinkedHashSet<String> book = new LinkedHashSet<>(List.of("An", "Binh", "Chi", "Dung"));

        System.out.println(book.getFirst() + " " + book.getLast());
        System.out.println(book.reversed());                  // khung nhìn ngược

        book.addLast("An");                                   // đã có: dời xuống cuối
        book.addFirst("Dung");                                // đã có: dời lên đầu
        System.out.println(book);

        System.out.println(book.removeFirst() + " leaves, " + book);
    }
}
```

**Kết quả:**

```text
An Dung
[Dung, Chi, Binh, An]
[Dung, Binh, Chi, An]
Dung leaves, [Binh, Chi, An]
```

Khác với `add`, hai phương thức `addFirst` và `addLast` **có** dời phần tử đã có. Một dòng `addLast(x)` thay cho cặp `remove` rồi `add`. Nhớ khai báo biến kiểu `LinkedHashSet` hoặc `SequencedSet`, vì `Set` không có các phương thức này.

Với Java cũ hơn 21:

| Muốn | Viết |
| :--- | :--- |
| Phần tử đầu | `set.iterator().next()` |
| Phần tử cuối | Duyệt hết, hoặc chép sang `List` |
| Xóa phần tử đầu | `Iterator<E> it = set.iterator(); it.next(); it.remove();` |

---

## 3. Bên trong: các ngăn và sợi dây

### 3.1. Hai cấu trúc trong một

Mỗi nút của `LinkedHashSet` có thêm hai tham chiếu so với nút của `HashSet`:

```java
class Entry<E> {
    int hash;
    E item;
    Entry<E> next;       // nút kế tiếp TRONG NGĂN, như HashSet

    Entry<E> before;     // nút thêm vào ngay trước
    Entry<E> after;      // nút thêm vào ngay sau
}
```

![Các nút vẫn nằm trong ngăn theo mã băm, đồng thời được nối bằng sợi dây theo thứ tự thêm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/11-inside.png)

- **Muốn tìm** thì dùng ngăn: tính mã băm, tới thẳng ngăn. Sợi dây không tham gia.
- **Muốn duyệt** thì đi theo dây: từ đầu dây tới cuối dây. Các ngăn không tham gia.

Một phần tử, hai con đường dẫn tới nó, mỗi con đường phục vụ một mục đích.

### 3.2. Thêm và xóa

- **Thêm:** đặt vào ngăn như `HashSet`, rồi nối vào **cuối dây**. Vài phép gán, vẫn `O(1)`.
- **Xóa:** nhờ ngăn mà tìm thấy nút ngay, rồi cho nút trước và nút sau trên dây **bắt tay nhau**. Cũng `O(1)`.

![Xóa Minh: tìm qua ngăn, rồi nối Hoa thẳng tới An trên dây](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/11-remove.png)

Nhớ lại [bài LinkedList](./04-linked-list.md#5-tốc-độ-lý-thuyết-và-thực-tế): xóa ở giữa bị chậm vì phải **đi tìm**. Ở đây phần đi tìm đã có bảng băm lo, nên điểm yếu lớn nhất của danh sách liên kết biến mất. Hai cấu trúc bù cho nhau.

Khi bảng tăng số ngăn, các nút được xếp lại vào ngăn mới nhưng **sợi dây không đổi**. Vì vậy thứ tự luôn được giữ, khác hẳn [HashSet](./10-hash-set.md#52-thứ-tự-có-thể-tự-thay-đổi).

### 3.3. Tự lắp một cái

Không cần viết lại bảng băm. Dùng `HashMap` có sẵn làm phần "ngăn", ta chỉ viết phần "dây":

```java
import java.util.HashMap;
import java.util.Map;

class MyLinkedHashSet<E> {
    private static class Node<E> {
        final E item;
        Node<E> before;
        Node<E> after;

        Node(E item) {
            this.item = item;
        }
    }

    private final Map<E, Node<E>> index = new HashMap<>();   // tìm nút trong O(1)
    private Node<E> head;
    private Node<E> tail;

    boolean add(E item) {
        if (index.containsKey(item)) {
            return false;                                    // đã có: không đụng tới dây
        }
        Node<E> n = new Node<>(item);
        if (tail == null) {
            head = n;
        } else {
            tail.after = n;
            n.before = tail;
        }
        tail = n;
        index.put(item, n);
        return true;
    }

    boolean remove(E item) {
        Node<E> n = index.remove(item);
        if (n == null) {
            return false;
        }
        if (n.before == null) {
            head = n.after;
        } else {
            n.before.after = n.after;
        }
        if (n.after == null) {
            tail = n.before;
        } else {
            n.after.before = n.before;
        }
        return true;
    }

    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder();
        for (Node<E> n = head; n != null; n = n.after) {
            sb.append(n.item).append(n.after == null ? "" : " - ");
        }
        return sb.toString();
    }
}

public class Main {
    public static void main(String[] args) {
        MyLinkedHashSet<String> book = new MyLinkedHashSet<>();
        for (String s : new String[]{"Minh", "Lan", "Hoa", "Minh", "An"}) {
            System.out.print(book.add(s) + " ");
        }
        System.out.println("| " + book);
        book.remove("Lan");
        book.remove("An");
        book.add("Lan");
        System.out.println(book);
    }
}
```

**Kết quả:**

```text
true true true false true | Minh - Lan - Hoa - An
Minh - Hoa - Lan
```

Mẫu **bảng băm cộng danh sách liên kết đôi** này rất đáng nhớ. Nó là lời giải của bài phỏng vấn nổi tiếng "thiết kế bộ nhớ đệm LRU", sẽ gặp lại ở [bài 15](./15-linked-hash-map.md) về `LinkedHashMap`.

---

## 4. Tốc độ

Đo với 1 triệu số nguyên ngẫu nhiên trên máy của mình:

| Việc | `HashSet` | `LinkedHashSet` |
| :--- | ---: | ---: |
| Thêm 1 triệu phần tử | 270 tới 410 ms | 350 tới 460 ms |
| Hỏi `contains` 1 triệu lần | 130 tới 260 ms | 90 tới 190 ms |
| Duyệt hết | 36 tới 108 ms | 14 tới 62 ms |
| Bộ nhớ mỗi phần tử | Khoảng 41 byte | Khoảng 50 byte |

Thêm và tìm gần như ngang nhau. Duyệt thì `LinkedHashSet` lại **nhanh hơn**, vì nó đi thẳng theo dây, còn `HashSet` phải ngó qua **mọi ngăn, kể cả ngăn trống**.

Sự khác biệt trở nên cực lớn khi bảng to mà phần tử ít. Thêm 1 triệu số rồi xóa chỉ còn 100, bảng vẫn giữ hơn 2 triệu ngăn. Duyệt 100 lần:

| Lớp | Thời gian |
| :--- | ---: |
| `HashSet` | Khoảng 350 mili giây |
| `LinkedHashSet` | Dưới 0,5 mili giây |

![HashSet phải mở mọi ngăn kể cả ngăn trống, LinkedHashSet chỉ đi theo dây qua các phần tử thật](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/11-iterate.png)

---

## 5. Khi nào dùng LinkedHashSet?

| Tình huống | Vì sao |
| :--- | :--- |
| Bỏ trùng mà phải giữ thứ tự ban đầu | Việc sinh ra để dành cho nó |
| Danh sách mục xem gần đây, không lặp | Không trùng, có thứ tự, dời vị trí dễ |
| Kết quả hiển thị cho người dùng | Lần nào cũng cùng một thứ tự, không nhảy lung tung |
| Viết test, xuất file, ghi log | Kết quả ổn định, dễ so sánh |
| Giữ thứ tự cột, thứ tự trường khi đọc cấu hình | Người đọc thấy đúng như đã khai báo |

![Cần thứ tự nào thì chọn lớp đó: không cần, theo lúc thêm, hay tăng dần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/11-choose.png)

Không cần thứ tự thì `HashSet` tiết kiệm bộ nhớ hơn. Cần sắp xếp theo giá trị thì [`TreeSet`](./12-tree-set.md). Dù vậy, nhiều nhóm lập trình viên chọn luôn `LinkedHashSet` làm mặc định cho dữ liệu nhỏ, vì **kết quả ổn định giúp tìm lỗi dễ hơn** mà cái giá gần như không đáng kể.

---

## 6. Bốn bài toán thực tế

### 6.1. Bỏ trùng, giữ thứ tự

```java
import java.util.ArrayList;
import java.util.LinkedHashSet;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> tags = List.of("java", "oop", "java", "sql", "oop", "git");
        List<String> unique = new ArrayList<>(new LinkedHashSet<>(tags));
        System.out.println(unique);
        System.out.println(tags.stream().distinct().toList());     // Stream cũng làm được
    }
}
```

**Kết quả:**

```text
[java, oop, sql, git]
[java, oop, sql, git]
```

Một dòng. `stream().distinct()` bên trong cũng dựa vào `LinkedHashSet` hoặc cách làm tương đương để giữ thứ tự.

### 6.2. Danh sách tìm kiếm gần đây

Tìm lại một từ cũ thì nó phải **nhảy lên đầu**, không được xuất hiện hai lần:

```java
import java.util.LinkedHashSet;
import java.util.Set;

class RecentSearches {
    private final int limit;
    private final LinkedHashSet<String> items = new LinkedHashSet<>();

    RecentSearches(int limit) {
        this.limit = limit;
    }

    void search(String text) {
        items.addFirst(text);              // mới thì vào đầu, có rồi thì dời lên đầu
        if (items.size() > limit) {
            items.removeLast();            // quên mục cũ nhất
        }
    }

    Set<String> list() {
        return items;
    }
}

public class Main {
    public static void main(String[] args) {
        RecentSearches recent = new RecentSearches(3);
        for (String s : new String[]{"java", "mysql", "spring", "java", "docker"}) {
            recent.search(s);
            System.out.println("search " + s + " -> " + recent.list());
        }
    }
}
```

**Kết quả:**

```text
search java -> [java]
search mysql -> [mysql, java]
search spring -> [spring, mysql, java]
search java -> [java, spring, mysql]
search docker -> [docker, java, spring]
```

![Tìm java lần nữa thì java nhảy lên đầu, thêm docker thì mysql ở cuối bị quên](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/11-recent.png)

Làm bằng `ArrayList` cũng được, nhưng phải tự `remove` rồi `add(0, x)`, cả hai đều `O(n)`.

### 6.3. Ký tự đầu tiên không lặp

**Đề:** trong `"swiss"`, ký tự đầu tiên chỉ xuất hiện một lần là `w`.

**Ý tưởng:** giữ hai tập hợp: những chữ **đang là duy nhất** (cần thứ tự), và những chữ **đã bị loại**.

```java
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.Set;

public class Main {
    static String firstUnique(String s) {
        Set<Character> unique = new LinkedHashSet<>();
        Set<Character> repeated = new HashSet<>();
        for (char c : s.toCharArray()) {
            if (repeated.contains(c)) {
                continue;
            }
            if (!unique.add(c)) {               // gặp lần thứ hai
                unique.remove(c);
                repeated.add(c);
            }
        }
        return unique.isEmpty() ? "none" : String.valueOf(unique.iterator().next());
    }

    public static void main(String[] args) {
        System.out.println(firstUnique("swiss") + " " + firstUnique("level") + " " + firstUnique("aabb"));
    }
}
```

**Kết quả:**

```text
w v none
```

![Đi qua swiss: s bị loại, còn lại w và i theo thứ tự, w đứng đầu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/11-first-unique.png)

Điểm hay: chỉ đi qua chuỗi **một lần**, và lúc nào cũng trả lời được ngay. Dùng được cho cả dữ liệu đến liên tục không biết khi nào hết.

### 6.4. Phần chung theo thứ tự ưu tiên

**Đề:** người dùng xếp các ngôn ngữ mình thích theo thứ tự. Chọn ngôn ngữ đầu tiên mà trang web có hỗ trợ.

```java
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<String> supported = Set.of("en", "vi", "ja");
        LinkedHashSet<String> preferred = new LinkedHashSet<>(List.of("fr", "vi", "en"));

        preferred.retainAll(supported);          // giữ nguyên thứ tự ưu tiên của người dùng
        System.out.println(preferred);
        System.out.println(preferred.isEmpty() ? "en" : preferred.getFirst());
    }
}
```

**Kết quả:**

```text
[vi, en]
vi
```

`retainAll` và `removeAll` chỉ bỏ bớt phần tử, không xáo trộn những phần tử còn lại. Muốn kết quả theo thứ tự của bên nào thì **gọi trên bên đó**.

---

## 7. So sánh ba loại Set

| | `HashSet` | `LinkedHashSet` | `TreeSet` |
| :--- | :---: | :---: | :---: |
| Bên trong | Bảng băm | Bảng băm và dây | Cây đỏ đen |
| Thứ tự | Không hứa | Lúc thêm vào | Tăng dần |
| Thứ tự có tự đổi không | Có thể | Không | Không |
| `add`, `contains`, `remove` | `O(1)` | `O(1)` | `O(log n)` |
| Duyệt | Qua mọi ngăn | Theo dây | Theo cây |
| Bộ nhớ mỗi phần tử | Khoảng 41 byte | Khoảng 50 byte | Khoảng 40 byte |
| Lấy đầu, cuối | Không có | Java 21 | `first()`, `last()` |
| Tìm gần nhất, lấy khoảng | Không | Không | Có |
| `null` | Được một | Được một | Không |

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Bằng nhau không?

```java
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<Integer> a = new LinkedHashSet<>(List.of(1, 2, 3));
        Set<Integer> b = new LinkedHashSet<>(List.of(3, 2, 1));
        System.out.println(a.equals(b));
        System.out.println(a.toString().equals(b.toString()));
        System.out.println(List.copyOf(a).equals(List.copyOf(b)));
    }
}
```

**Kết quả:**

```text
true
false
false
```

`LinkedHashSet` nhớ thứ tự nhưng vẫn là `Set`, nên `equals` **không** kể thứ tự. Muốn so cả thứ tự thì chép sang `List`.

### 8.2. addAll với phần tử đã có

```java
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<String> s = new LinkedHashSet<>(List.of("c", "a"));
        s.addAll(List.of("a", "b", "c"));
        System.out.println(s);
    }
}
```

**Kết quả:**

```text
[c, a, b]
```

`a` và `c` đã có nên đứng yên, chỉ `b` được nối vào cuối.

### 8.3. Khung nhìn ngược

```java
import java.util.LinkedHashSet;
import java.util.List;
import java.util.SequencedSet;

public class Main {
    public static void main(String[] args) {
        SequencedSet<Integer> s = new LinkedHashSet<>(List.of(1, 2, 3));
        SequencedSet<Integer> r = s.reversed();
        r.addFirst(9);
        System.out.println(s + " " + r);
    }
}
```

**Kết quả:**

```text
[1, 2, 3, 9] [9, 3, 2, 1]
```

`reversed()` là khung nhìn, không phải bản sao. Thêm vào **đầu** của bản ngược chính là thêm vào **cuối** của bản gốc.

---

## 9. Ví dụ tổng hợp: danh sách phát không lặp

**Yêu cầu:** làm hàng chờ phát nhạc cho một bữa tiệc.

- Ai cũng thêm bài được, nhưng một bài đang chờ thì không thêm lần nữa.
- Khách bấm "ưu tiên" thì bài nhảy lên đầu hàng.
- Bài đã phát được ghi vào lịch sử, theo đúng thứ tự phát, không lặp.
- Không phát lại bài đã nằm trong 2 bài gần nhất.
- Hết hàng chờ thì tự phát lại từ lịch sử, bắt đầu từ bài lâu chưa nghe nhất.

```java
import java.util.LinkedHashSet;

class PartyPlayer {
    private static final int COOLDOWN = 2;
    private final LinkedHashSet<String> waiting = new LinkedHashSet<>();
    private final LinkedHashSet<String> history = new LinkedHashSet<>();   // cuối dây là vừa phát

    boolean request(String song) {
        if (playedRecently(song)) {
            System.out.println("  " + song + " was just played");
            return false;
        }
        return waiting.add(song);                     // false: đã có trong hàng chờ
    }

    void vip(String song) {
        waiting.addFirst(song);                       // mới hay cũ đều lên đầu
    }

    private boolean playedRecently(String song) {
        int seen = 0;
        for (String s : history.reversed()) {         // đi ngược từ bài vừa phát
            if (seen++ == COOLDOWN) {
                return false;
            }
            if (s.equals(song)) {
                return true;
            }
        }
        return false;
    }

    String playNext() {
        String song;
        if (!waiting.isEmpty()) {
            song = waiting.removeFirst();
        } else if (!history.isEmpty()) {
            song = history.getFirst();                // lâu chưa nghe nhất
        } else {
            return "silence";
        }
        history.addLast(song);                        // phát lại thì dời xuống cuối
        return song;
    }

    void print() {
        System.out.println("  waiting " + waiting + " history " + history);
    }
}

public class Main {
    public static void main(String[] args) {
        PartyPlayer p = new PartyPlayer();
        System.out.println(p.request("Rain") + " " + p.request("Sun")
                + " " + p.request("Moon") + " " + p.request("Rain"));
        p.vip("Moon");
        p.print();

        System.out.println("play " + p.playNext());
        System.out.println("play " + p.playNext());
        p.request("Rain");
        p.print();

        for (int i = 0; i < 4; i++) {
            System.out.println("play " + p.playNext());
        }
        p.print();
    }
}
```

**Kết quả:**

```text
true true true false
  waiting [Moon, Rain, Sun] history []
play Moon
play Rain
  Rain was just played
  waiting [Sun] history [Moon, Rain]
play Sun
play Moon
play Rain
play Sun
  waiting [] history [Moon, Rain, Sun]
```

![Hàng chờ và lịch sử là hai sợi dây: bài phát xong đi từ đầu dây này sang cuối dây kia](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/11-party.png)

**Nhìn lại:**

- `add` và `addFirst` xử lý phần tử đã có **khác nhau**, và chương trình tận dụng cả hai: yêu cầu thường thì đứng yên tại chỗ, ưu tiên thì nhảy lên đầu.
- `history.addLast(song)` vừa ghi bài mới, vừa dời bài phát lại xuống cuối. Nhờ vậy đầu dây **luôn** là bài lâu chưa nghe nhất, không cần lưu thời gian.
- Ý tưởng "vừa dùng thì dời xuống cuối, cần bỏ thì bỏ ở đầu" chính là bộ nhớ đệm **LRU** mà mọi hệ thống lớn đều dùng.

**Tự thử thêm:** giới hạn mỗi khách tối đa 3 bài trong hàng chờ, và cho phép bỏ phiếu để bài nhiều phiếu lên trước.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Nghĩ `add` lại sẽ đưa phần tử xuống cuối | Vị trí không đổi. Dùng `addLast`, hoặc `remove` rồi `add` |
| 2 | Nhầm "giữ thứ tự thêm" với "sắp xếp" | Cần tăng dần thì dùng `TreeSet` |
| 3 | So thứ tự hai `LinkedHashSet` bằng `equals` | Không kể thứ tự. Chép sang `List` rồi so |
| 4 | Khai báo `Set<...>` rồi gọi `getFirst()` | Lỗi biên dịch. Khai báo `LinkedHashSet` hoặc `SequencedSet` |
| 5 | Tìm cách lấy phần tử thứ `i` | Không có. Chép sang `List` |
| 6 | Trả về `HashSet` cho danh sách hiển thị | Thứ tự nhảy lung tung giữa các lần. Dùng `LinkedHashSet` |
| 7 | Gọi `retainAll` trên sai bên | Kết quả theo thứ tự của bên kia |
| 8 | Quên `equals`, `hashCode` | Vẫn bị trùng, y như `HashSet` |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - `LinkedHashSet` = **`HashSet` + sợi dây** ghi thứ tự thêm vào.
> - Không trùng, tìm `O(1)`, và thứ tự **được hứa**, không đổi khi bảng lớn lên.
> - `add` phần tử đã có: **đứng yên**. `addFirst`, `addLast` (Java 21): **dời chỗ**.
> - Mỗi nút có thêm `before` và `after`. Tìm thì dùng ngăn, duyệt thì đi theo dây.
> - Xóa ở giữa là `O(1)`, vì bảng băm tìm hộ, dây chỉ việc nối lại.
> - Duyệt nhanh hơn `HashSet`, nhất là khi bảng to mà ít phần tử. Tốn thêm khoảng 9 byte mỗi phần tử.
> - Dùng cho: bỏ trùng giữ thứ tự, mục gần đây, kết quả hiển thị ổn định.
> - `equals` vẫn theo luật của `Set`: không kể thứ tự.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Đoán kết quả: ai đổi chỗ?

```java
import java.util.LinkedHashSet;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        LinkedHashSet<String> set = new LinkedHashSet<>(List.of("A", "B", "C"));
        set.add("A");
        System.out.println(set);

        set.remove("A");
        set.add("A");
        System.out.println(set);

        set.addFirst("C");
        System.out.println(set + " " + set.getLast());
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`add` một phần tử đã có thì không làm gì. `addFirst` của Java 21 thì khác: nó **dời** phần tử đã có lên đầu.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
[A, B, C]
[B, C, A]
[C, B, A] A
```

Muốn "làm mới" vị trí của một phần tử thì xóa rồi thêm lại, hoặc dùng `addFirst`, `addLast`.

</details>

### 12.2. Vừa: Danh sách nguyên liệu

Ba món ăn cần các nguyên liệu dưới đây. In danh sách đi chợ: mỗi thứ một lần, theo thứ tự gặp lần đầu, có đánh số.

```java
List<String> soup = List.of("onion", "carrot", "beef");
List<String> salad = List.of("carrot", "tomato", "onion");
List<String> stew = List.of("beef", "potato");
```

**Kết quả cần in ra:**

```text
1. onion
2. carrot
3. beef
4. tomato
5. potato
```

<details>
<summary><b>Gợi ý</b></summary>

Đổ cả ba danh sách vào một `LinkedHashSet` bằng `addAll`. `Set` không có chỉ số, nên tự giữ một biến đếm khi in.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        List<String> soup = List.of("onion", "carrot", "beef");
        List<String> salad = List.of("carrot", "tomato", "onion");
        List<String> stew = List.of("beef", "potato");

        Set<String> shopping = new LinkedHashSet<>();
        for (List<String> recipe : List.of(soup, salad, stew)) {
            shopping.addAll(recipe);
        }

        int number = 1;
        for (String item : shopping) {
            System.out.println(number++ + ". " + item);
        }
    }
}
```

Dùng `HashSet` vẫn đủ món, nhưng thứ tự lộn xộn và có thể khác đi khi thêm món mới. Người đi chợ sẽ phải chạy qua chạy lại.

</details>

### 12.3. Khó: Tab trình duyệt mở gần đây

Trình duyệt cho mở tối đa 3 tab. Mở lại một tab đã có thì chỉ chuyển nó thành **mới dùng nhất**. Mở tab thứ tư thì đóng tab **lâu chưa dùng nhất**. Viết lớp `TabBar` và in trạng thái sau mỗi lần mở.

**Kết quả cần in ra** khi mở lần lượt `mail`, `news`, `mail`, `docs`, `maps`:

```text
[mail]
[mail, news]
[news, mail]
[news, mail, docs]
[mail, docs, maps] closed news
```

<details>
<summary><b>Gợi ý</b></summary>

Để tab cũ nhất ở đầu, mới nhất ở cuối. Mỗi lần mở: xóa (nếu có) rồi thêm lại. Quá 3 thì `removeFirst()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.LinkedHashSet;

class TabBar {
    private static final int LIMIT = 3;

    private final LinkedHashSet<String> tabs = new LinkedHashSet<>();

    void open(String name) {
        tabs.remove(name);
        tabs.add(name);
        String closed = tabs.size() > LIMIT ? tabs.removeFirst() : null;
        System.out.println(tabs + (closed == null ? "" : " closed " + closed));
    }
}

public class Main {
    public static void main(String[] args) {
        TabBar bar = new TabBar();
        for (String name : new String[] {"mail", "news", "mail", "docs", "maps"}) {
            bar.open(name);
        }
    }
}
```

Vì `mail` được mở lại nên `news` mới là tab lâu chưa dùng nhất. Đây chính là chính sách **LRU**, sẽ gặp lại ở [bài 15](./15-linked-hash-map.md#4-bộ-nhớ-đệm-lru) với `LinkedHashMap`.

</details>

---

## 13. Câu hỏi ôn tập

### Cơ bản

<details>
<summary><b>Câu 1:</b> <code>LinkedHashSet</code> khác <code>HashSet</code> ở điểm nào?</summary>

Nhớ thứ tự thêm vào. Các đặc điểm khác như không trùng, `O(1)`, cho một `null` đều giống nhau.

</details>

<details>
<summary><b>Câu 2:</b> Thứ tự của <code>LinkedHashSet</code> có được bảo đảm không?</summary>

Có, tài liệu Java hứa rõ. Khác với `HashSet`, nơi thứ tự có thể tự đổi.

</details>

<details>
<summary><b>Câu 3:</b> Giữ thứ tự thêm vào có phải là sắp xếp không?</summary>

Không. Thêm 3, 1, 2 thì duyệt ra 3, 1, 2. Cần tăng dần thì dùng `TreeSet`.

</details>

<details>
<summary><b>Câu 4:</b> <code>LinkedHashSet</code> có quan hệ gì với <code>HashSet</code> về mặt kế thừa?</summary>

Kế thừa `HashSet`, bên trong dùng `LinkedHashMap` thay cho `HashMap`.

</details>

<details>
<summary><b>Câu 5:</b> Phần tử cần có <code>equals</code> và <code>hashCode</code> không?</summary>

Có, y như `HashSet`, vì nó vẫn tìm bằng bảng băm. Sợi dây chỉ để nhớ thứ tự, không giúp gì cho việc nhận ra phần tử trùng.

</details>

### Vị trí

<details>
<summary><b>Câu 6:</b> Tập hợp đang là A, B, C. Gọi <code>add("A")</code> thì thứ tự thành gì?</summary>

Vẫn là A, B, C. Phần tử đã có thì đứng yên. `add` trả về `false` và không làm gì cả. Muốn dời xuống cuối thì xem câu tiếp theo.

</details>

<details>
<summary><b>Câu 7:</b> Muốn đưa A xuống cuối thì làm sao?</summary>

`remove("A")` rồi `add("A")`, hoặc `addLast("A")` từ Java 21.

</details>

<details>
<summary><b>Câu 8:</b> <code>add</code> và <code>addLast</code> xử lý phần tử đã có khác nhau thế nào?</summary>

`add` bỏ qua và trả về `false`. `addLast` dời phần tử đó xuống cuối.

</details>

<details>
<summary><b>Câu 9:</b> Lấy phần tử đầu tiên trong Java 21 và trong Java cũ?</summary>

Java 21: `getFirst()`. Java cũ: `set.iterator().next()`. Tập hợp rỗng thì cả hai đều ném `NoSuchElementException`.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao khai báo <code>Set&lt;String&gt; s = new LinkedHashSet&lt;&gt;()</code> thì không gọi được <code>s.getFirst()</code>?</summary>

Vì interface `Set` không có phương thức đó. Khai báo `LinkedHashSet` hoặc `SequencedSet`.

</details>

<details>
<summary><b>Câu 11:</b> <code>reversed()</code> trả về bản sao hay khung nhìn?</summary>

Khung nhìn. Sửa qua nó là sửa tập hợp gốc. Nó chỉ là cách nhìn ngược, không chép phần tử nào, nên gọi rất rẻ. Muốn bản riêng thì `new LinkedHashSet<>(set.reversed())`.

</details>

### Bên trong

<details>
<summary><b>Câu 12:</b> Nút của <code>LinkedHashSet</code> có gì hơn nút của <code>HashSet</code>?</summary>

Hai tham chiếu `before` và `after`, tạo thành danh sách liên kết đôi theo thứ tự thêm vào.

</details>

<details>
<summary><b>Câu 13:</b> Khi tìm một phần tử thì dùng ngăn hay dùng dây?</summary>

Dùng ngăn, qua mã băm, nên là `O(1)`. Dây chỉ dùng khi duyệt.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao xóa phần tử ở giữa là <code>O(1)</code>, trong khi <code>LinkedList</code> là <code>O(n)</code>?</summary>

Vì bảng băm tìm ra nút ngay, không phải đi từ đầu. Phần nối lại dây thì vốn đã là `O(1)`.

</details>

<details>
<summary><b>Câu 15:</b> Khi bảng tăng số ngăn, thứ tự có bị ảnh hưởng không?</summary>

Không. Các nút được xếp lại vào ngăn mới, nhưng sợi dây giữ nguyên.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao sợi dây phải là liên kết đôi?</summary>

Để khi xóa một nút có thể nối nút trước với nút sau ngay, không phải đi tìm nút trước.

</details>

### Tốc độ

<details>
<summary><b>Câu 17:</b> Vì sao duyệt <code>LinkedHashSet</code> thường nhanh hơn <code>HashSet</code>?</summary>

Nó đi theo dây, chỉ qua các phần tử thật. `HashSet` phải xem mọi ngăn, kể cả ngăn trống.

</details>

<details>
<summary><b>Câu 18:</b> Khi nào chênh lệch đó lớn nhất?</summary>

Khi bảng có rất nhiều ngăn mà chỉ còn ít phần tử, ví dụ sau khi thêm nhiều rồi xóa gần hết.

</details>

<details>
<summary><b>Câu 19:</b> Cái giá của <code>LinkedHashSet</code> là gì?</summary>

Tốn thêm bộ nhớ cho hai tham chiếu mỗi phần tử, khoảng 50 byte so với 41 byte của `HashSet`.

</details>

### Ứng dụng

<details>
<summary><b>Câu 20:</b> Bỏ phần tử trùng của <code>List</code> mà giữ thứ tự bằng một dòng?</summary>

`new ArrayList<>(new LinkedHashSet<>(list))`. Mỗi phần tử giữ ở vị trí gặp lần đầu. Dùng stream thì là `list.stream().distinct().toList()`.

</details>

<details>
<summary><b>Câu 21:</b> Làm danh sách 10 mục xem gần đây bằng <code>LinkedHashSet</code> thế nào?</summary>

`addFirst(x)` khi xem một mục, nếu `size() > 10` thì `removeLast()`.

</details>

<details>
<summary><b>Câu 22:</b> Tìm ký tự đầu tiên không lặp trong một lần duyệt?</summary>

Dùng `LinkedHashSet` giữ các ký tự đang duy nhất và `HashSet` giữ các ký tự đã lặp. Kết quả là phần tử đầu của tập thứ nhất.

</details>

<details>
<summary><b>Câu 23:</b> Kể ba tình huống nên chọn <code>LinkedHashSet</code> thay cho <code>HashSet</code>.</summary>

Bỏ trùng mà giữ thứ tự, danh sách hiển thị cho người dùng, và kết quả dùng trong test hoặc xuất file cần ổn định.

</details>

<details>
<summary><b>Câu 24:</b> Lấy phần chung của <code>a</code> và <code>b</code> theo thứ tự của <code>a</code>?</summary>

Chép `a` ra `LinkedHashSet` rồi gọi `retainAll(b)`. Thứ tự theo tập được chép ra, nên muốn theo `b` thì chép `b`.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao kết quả ổn định giúp ích khi tìm lỗi?</summary>

Vì chạy lại vẫn ra cùng một thứ tự, dễ so sánh giữa các lần và dễ tái hiện lỗi.

</details>

### Mở rộng

<details>
<summary><b>Câu 26:</b> Hai <code>LinkedHashSet</code> cùng phần tử nhưng khác thứ tự thì <code>equals</code> ra gì?</summary>

`true`, vì theo luật của `Set` thì thứ tự không tính. Cần so cả thứ tự thì đổi sang danh sách trước: `new ArrayList<>(a).equals(new ArrayList<>(b))`.

</details>

<details>
<summary><b>Câu 27:</b> Mẫu bảng băm cộng danh sách liên kết đôi dùng để làm gì nổi tiếng nhất?</summary>

Bộ nhớ đệm LRU: tìm `O(1)`, dời phần tử vừa dùng `O(1)`, bỏ phần tử lâu không dùng `O(1)`.

</details>

<details>
<summary><b>Câu 28:</b> LRU nghĩa là gì?</summary>

*Least Recently Used*: khi hết chỗ thì bỏ phần tử lâu nhất chưa được dùng.

</details>

<details>
<summary><b>Câu 29:</b> <code>LinkedHashSet</code> có an toàn khi nhiều luồng cùng dùng không?</summary>

Không. Có thể bọc bằng `Collections.synchronizedSet(...)`, và khi duyệt vẫn phải tự khóa.

</details>

<details>
<summary><b>Câu 30:</b> Tập hợp nhỏ, chọn <code>HashSet</code> hay <code>LinkedHashSet</code>?</summary>

Cả hai đều được. `LinkedHashSet` thường tiện hơn vì thứ tự ổn định, còn chênh lệch bộ nhớ không đáng kể.

</details>

---

| [« Bài 10: Tập hợp băm (HashSet)](./10-hash-set.md) | [Về đầu trang](#bài-11-tập-hợp-giữ-thứ-tự-linkedhashset) | [Bài 12: Tập hợp sắp xếp (TreeSet) »](./12-tree-set.md) |
| :--- | :---: | ---: |
