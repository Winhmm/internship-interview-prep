# Bài 4: Danh sách liên kết (LinkedList)

> **Java Core · Collections · Bài 4/17**
>
> `LinkedList` ký cùng hợp đồng `List` với `ArrayList`, nhưng bên trong hoàn toàn khác: không có mảng nào cả, chỉ có các **nút** móc vào nhau. Sách hay viết "chèn, xóa nhiều thì dùng `LinkedList`". Bài này sẽ kiểm tra câu đó bằng **số đo thật**, và bạn sẽ thấy sự thật phức tạp hơn. Nửa sau của bài dành cho một thứ rất đáng học dù ít khi dùng `LinkedList` trong công việc: các **bài toán danh sách liên kết** có mặt trong gần như mọi buổi phỏng vấn.

**Sau bài này bạn sẽ nắm được:**

- [x] Nút là gì, và danh sách liên kết đôi được móc nối ra sao
- [x] Thêm, xóa ở hai đầu, và chọn đúng giữa nhóm ném lỗi với nhóm trả về `null`
- [x] Vì sao chen thì nhanh mà tìm tới chỗ cần chen lại chậm
- [x] Vì sao vòng lặp `get(i)` trên `LinkedList` là một thảm họa
- [x] Khi nào nên, và khi nào không nên dùng `LinkedList`
- [x] Tự viết một danh sách liên kết đôi
- [x] Bốn bài toán phỏng vấn: đảo ngược, tìm giữa, phát hiện vòng, gộp

**Bản đồ bài học:**

```mermaid
mindmap
  root((LinkedList))
    Nút
      item
      next
      prev
    Thao tác
      Hai đầu nhanh
      Giữa phải đi tìm
    Hai vai trò
      List
      Deque
    Tốc độ
      Lý thuyết
      Đo thật
      Bộ nhớ
    So với ArrayList
      Thường thua
      Thắng ở đầu
    Phỏng vấn
      Đảo ngược
      Rùa và thỏ
      Phát hiện vòng
      Gộp
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Hãy **vẽ ra giấy**. Mọi lỗi với danh sách liên kết đều là lỗi nối sai mũi tên, và nhìn code thì khó thấy hơn nhìn hình rất nhiều.
> 2. Khi dạy, cho mỗi học sinh cầm một tờ giấy ghi một chữ, tay kia **chỉ vào** bạn kế tiếp. Muốn chen thêm một bạn, chỉ hai người đổi hướng tay. Muốn tìm bạn thứ 5, phải đi theo từng cánh tay. Đó là toàn bộ bài học.
> 3. Cho lớp **đoán trước** kết quả ở [mục 5.3](#53-đo-thật) rồi mới mở bảng số liệu.

> [!NOTE]
> **Kiến thức cần có trước:** [List](./02-list.md) và [ArrayList](./03-array-list.md). Bạn cũng cần hiểu [tham chiếu](../oop/01-class-and-object.md#49-gán-tham-chiếu-không-tạo-bản-sao), vì nút chỉ là đối tượng giữ tham chiếu tới đối tượng khác.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [LinkedList là gì?](#1-linkedlist-là-gì)
2. [Các thao tác](#2-các-thao-tác)
3. [Bên trong LinkedList có gì?](#3-bên-trong-linkedlist-có-gì)
4. [Tự viết một danh sách liên kết đôi](#4-tự-viết-một-danh-sách-liên-kết-đôi)
5. [Tốc độ: lý thuyết và thực tế](#5-tốc-độ-lý-thuyết-và-thực-tế)
6. [Duyệt cho đúng](#6-duyệt-cho-đúng)
7. [Dùng làm hàng đợi và ngăn xếp](#7-dùng-làm-hàng-đợi-và-ngăn-xếp)
8. [Bốn bài toán phỏng vấn kinh điển](#8-bốn-bài-toán-phỏng-vấn-kinh-điển)
9. [ArrayList hay LinkedList?](#9-arraylist-hay-linkedlist)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Ví dụ tổng hợp: nút lùi và tiến của trình duyệt](#11-ví-dụ-tổng-hợp-nút-lùi-và-tiến-của-trình-duyệt)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Một đoàn tàu gồm nhiều toa, mỗi toa **móc** vào toa trước và toa sau.

- Muốn **thêm một toa ở đầu hay ở cuối**: móc vào là xong, không toa nào phải nhúc nhích.
- Muốn **chen một toa vào giữa**: tháo một mối nối, móc hai đầu toa mới vào. Đoàn tàu dài 5 toa hay 500 toa thì công sức như nhau.
- Nhưng muốn **tìm toa số 7**: toa không đánh số bên ngoài, bạn phải lên toa đầu rồi đi qua từng toa một, vừa đi vừa đếm.

So với kệ sách ở [bài ArrayList](./03-array-list.md): kệ sách tìm thì nhanh mà chen thì mệt, đoàn tàu chen thì nhanh mà tìm thì mệt. Vấn đề là muốn **chen vào chỗ nào thì phải tìm tới chỗ đó trước**. Câu này là chìa khóa của cả bài.

![Đoàn tàu: thêm toa ở đầu hay cuối chỉ cần móc vào, chen giữa chỉ tháo một mối nối, nhưng tìm toa số 7 phải đi từng toa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/04-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Nút (node)** | Hộp nhỏ chứa dữ liệu và địa chỉ của nút bên cạnh | Một toa tàu |
| **`next`, `prev`** | Tham chiếu tới nút kế tiếp, nút liền trước | Hai cái móc của toa |
| **Đầu (head, `first`)** | Nút đầu tiên | Toa đầu |
| **Đuôi (tail, `last`)** | Nút cuối cùng | Toa cuối |
| **Liên kết đơn** | Mỗi nút chỉ biết nút kế tiếp | Đường một chiều |
| **Liên kết đôi** | Mỗi nút biết cả nút trước và nút sau | Đường hai chiều |
| **Duyệt (traverse)** | Đi theo `next` từ nút này sang nút khác | Đi dọc đoàn tàu |
| **Deque** | Hàng đợi thêm và lấy được ở cả hai đầu | Đoàn tàu móc thêm được ở hai đầu |
| **Bộ nhớ đệm (cache)** | Vùng nhớ nhỏ, rất nhanh, nằm ngay trong bộ xử lý | Mặt bàn, so với tủ hồ sơ ở phòng khác |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 5.1, 9 | Hiểu các nút móc nối ra sao, biết chọn `LinkedList` hay `ArrayList` |
| **Lần hai** | 4, 5.2, 5.3, 5.4, 6, 7, 11 | Tự viết được, giải thích được số đo |
| **Khi ôn phỏng vấn** | 8, 10 | Giải bốn bài toán kinh điển và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. LinkedList là gì?

### 1.1. Từ mảng tới các nút

Mảng cất phần tử ở những ô **liền nhau**. Danh sách liên kết cất mỗi phần tử trong một **nút riêng**, nằm rải rác bất kỳ đâu trong bộ nhớ, và mỗi nút ghi lại địa chỉ của nút bên cạnh.

![Mảng nằm liền một khối, các nút của LinkedList nằm rải rác và chỉ địa chỉ cho nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/04-memory.png)

`LinkedList` của Java là danh sách liên kết **đôi**: mỗi nút biết cả nút trước lẫn nút sau.

### 1.2. Đặc điểm

| Đặc điểm | |
| :--- | :--- |
| Thứ tự | Giữ đúng thứ tự thêm vào |
| Phần tử trùng, `null` | Cho phép |
| Lấy theo chỉ số | Chậm, phải đi từng nút |
| Thêm, xóa ở hai đầu | Rất nhanh |
| Thêm, xóa ở giữa | Nối thì nhanh, tìm tới chỗ đó thì chậm |
| Sức chứa | Không có khái niệm này, thêm nút nào tạo nút đó |
| An toàn khi nhiều luồng cùng sửa | Không |

### 1.3. Hai vai trò cùng lúc

`LinkedList` cài đặt **cả `List` lẫn `Deque`**:

```java
import java.util.Deque;
import java.util.LinkedList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        LinkedList<String> train = new LinkedList<>(List.of("A", "B", "C"));

        List<String> asList = train;               // nhìn như danh sách: có vị trí
        System.out.println(asList.get(1));

        Deque<String> asDeque = train;             // nhìn như hàng đợi hai đầu
        asDeque.addFirst("X");
        asDeque.addLast("Y");
        System.out.println(train);
    }
}
```

**Kết quả:**

```text
B
[X, A, B, C, Y]
```

Khai báo bằng `List` thì không thấy các phương thức riêng của `Deque`, và ngược lại. Hãy chọn kiểu khai báo theo **vai trò bạn cần**.

---

## 2. Các thao tác

### 2.1. Mọi thứ của List đều dùng được

`add`, `get`, `set`, `remove`, `contains`, `indexOf`, `sort`, `removeIf`... chạy **đúng như** với `ArrayList`, chỉ khác tốc độ. Xem lại ở [bài List](./02-list.md#2-làm-việc-theo-vị-trí).

### 2.2. Thao tác ở hai đầu

```java
import java.util.LinkedList;

public class Main {
    public static void main(String[] args) {
        LinkedList<String> line = new LinkedList<>();
        line.addLast("An");                      // xếp vào cuối hàng
        line.addLast("Binh");
        line.addFirst("Emergency");              // ưu tiên lên đầu
        System.out.println(line);

        System.out.println(line.peekFirst());    // chỉ nhìn, không lấy ra
        System.out.println(line.pollFirst());    // lấy ra
        System.out.println(line.pollLast());
        System.out.println(line);
    }
}
```

**Kết quả:**

```text
[Emergency, An, Binh]
Emergency
Emergency
Binh
[An]
```

**Theo dõi hàng người:** An vào cuối, Bình vào cuối, rồi ca cấp cứu được đưa **lên đầu**: `[Emergency, An, Binh]`. `peekFirst()` chỉ nhìn nên `Emergency` in ra hai lần: một lần do nhìn, một lần do `pollFirst()` lấy ra thật. `pollLast()` lấy Bình từ phía cuối. Còn lại An.

### 2.3. Hai nhóm: ném lỗi hay trả về null?

Mỗi thao tác hai đầu có **hai phiên bản**, khác nhau khi danh sách **rỗng**:

| Việc | Rỗng thì ném lỗi | Rỗng thì trả về `null` |
| :--- | :--- | :--- |
| Xem phần tử đầu | `getFirst()` | `peekFirst()` |
| Xem phần tử cuối | `getLast()` | `peekLast()` |
| Lấy ra ở đầu | `removeFirst()` | `pollFirst()` |
| Lấy ra ở cuối | `removeLast()` | `pollLast()` |

```java
import java.util.LinkedList;
import java.util.NoSuchElementException;

public class Main {
    public static void main(String[] args) {
        LinkedList<String> empty = new LinkedList<>();
        System.out.println(empty.pollFirst());
        try {
            empty.removeFirst();
        } catch (NoSuchElementException e) {
            System.out.println("NoSuchElementException");
        }
    }
}
```

**Kết quả:**

```text
null
NoSuchElementException
```

**Chọn thế nào?** Nếu rỗng là chuyện **bình thường** (không còn ai chờ), dùng `poll`, `peek` rồi kiểm tra `null`. Nếu rỗng nghĩa là **code sai ở đâu đó**, dùng `remove`, `get` để lỗi lộ ra ngay.

---

## 3. Bên trong LinkedList có gì?

### 3.1. Nút, đầu và đuôi

Rút gọn mã nguồn trong JDK:

```java
public class LinkedList<E> {
    private int size;
    private Node<E> first;       // toa đầu
    private Node<E> last;        // toa cuối

    private static class Node<E> {
        E item;                  // dữ liệu
        Node<E> next;            // toa sau
        Node<E> prev;            // toa trước
    }
}
```

![Ba nút A, B, C, mỗi nút có prev, item, next, first trỏ vào A và last trỏ vào C](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/04-node.png)

`prev` của nút đầu và `next` của nút cuối là `null`: phía đó không còn toa nào. Nhờ giữ sẵn `first` và `last`, hai đầu lúc nào cũng tới được ngay.

### 3.2. Thêm vào cuối

1. Tạo nút mới, `prev` của nó trỏ về nút cuối hiện tại.
2. `next` của nút cuối cũ trỏ tới nút mới.
3. `last` chuyển sang nút mới.

Dù danh sách dài bao nhiêu cũng chỉ ba việc này, nên là `O(1)`. Không bao giờ phải chép sang chỗ lớn hơn như `ArrayList`.

### 3.3. Chen vào giữa

Chen `X` vào giữa `A` và `B` cần nối lại **bốn mũi tên**, không phần tử nào phải dời:

![Chen X giữa A và B: hai mũi tên của X nối ra hai bên, next của A và prev của B đổi sang X](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/04-insert.png)

> [!WARNING]
> **Thứ tự nối rất quan trọng.** Hãy nối hai mũi tên của nút **mới** trước, rồi mới đổi mũi tên của nút cũ. Nếu đổi `A.next` sang `X` trước khi ghi nhớ `B`, bạn mất dấu toàn bộ phần đuôi, giống như tháo móc mà không giữ toa sau.

### 3.4. Xóa một nút

Cho hai nút hai bên **bắt tay nhau**, bỏ qua nút ở giữa:

![Xóa B: next của A trỏ thẳng tới C, prev của C trỏ về A, B không còn ai giữ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/04-remove.png)

Nút `B` không còn ai trỏ tới, nên [Garbage Collector](../oop/01-class-and-object.md#413-thu-gom-rác-garbage-collection) sẽ dọn.

### 3.5. get(i) đi như thế nào?

Không có công thức tính địa chỉ như mảng. Phải bắt đầu từ một đầu và đi từng nút. JDK có một mẹo nhỏ: `i` nằm ở **nửa đầu** thì đi từ `first`, nằm ở **nửa sau** thì đi ngược từ `last`.

![Danh sách 8 nút: get(2) đi từ đầu, get(6) đi ngược từ cuối, xa nhất là ở giữa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/04-get.png)

Nhờ vậy, lấy ở hai đầu thì nhanh, còn lấy ở **chính giữa** là tệ nhất: phải đi qua nửa danh sách. Tính theo Big O vẫn là `O(n)`.

---

## 4. Tự viết một danh sách liên kết đôi

```java
class MyLinkedList<E> {
    private static class Node<E> {
        E item;
        Node<E> prev;
        Node<E> next;

        Node(E item) {
            this.item = item;
        }
    }

    private Node<E> first;
    private Node<E> last;
    private int size;

    void addLast(E item) {
        Node<E> n = new Node<>(item);
        if (last == null) {              // danh sách rỗng
            first = n;
        } else {
            n.prev = last;
            last.next = n;
        }
        last = n;
        size++;
    }

    void add(int index, E item) {
        if (index < 0 || index > size) {
            throw new IndexOutOfBoundsException("Index: " + index + ", Size: " + size);
        }
        if (index == size) {
            addLast(item);
            return;
        }
        Node<E> after = node(index);     // nút sẽ đứng ngay sau nút mới
        Node<E> before = after.prev;     // null nếu chen vào đầu
        Node<E> n = new Node<>(item);
        n.prev = before;                 // nối nút mới trước
        n.next = after;
        after.prev = n;                  // rồi mới đổi nút cũ
        if (before == null) {
            first = n;
        } else {
            before.next = n;
        }
        size++;
    }

    E get(int index) {
        return node(index).item;
    }

    E remove(int index) {
        Node<E> n = node(index);
        if (n.prev == null) {
            first = n.next;              // xóa nút đầu
        } else {
            n.prev.next = n.next;
        }
        if (n.next == null) {
            last = n.prev;               // xóa nút cuối
        } else {
            n.next.prev = n.prev;
        }
        size--;
        return n.item;
    }

    private Node<E> node(int index) {    // đi tới nút thứ index
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("Index: " + index + ", Size: " + size);
        }
        Node<E> n;
        if (index < size / 2) {          // nửa đầu: đi từ first
            n = first;
            for (int i = 0; i < index; i++) {
                n = n.next;
            }
        } else {                         // nửa sau: đi ngược từ last
            n = last;
            for (int i = size - 1; i > index; i--) {
                n = n.prev;
            }
        }
        return n;
    }

    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder();
        for (Node<E> n = first; n != null; n = n.next) {
            sb.append(n.item).append(n.next == null ? "" : " <-> ");
        }
        return sb.toString();
    }
}

public class Main {
    public static void main(String[] args) {
        MyLinkedList<String> list = new MyLinkedList<>();
        list.addLast("A");
        list.addLast("B");
        list.addLast("C");
        System.out.println(list);

        list.add(1, "X");
        list.add(0, "Start");
        System.out.println(list);

        System.out.println("removed " + list.remove(0) + ", " + list.remove(3));
        System.out.println(list + " | get(1) = " + list.get(1));
    }
}
```

**Kết quả:**

```text
A <-> B <-> C
Start <-> A <-> X <-> B <-> C
removed Start, C
A <-> X <-> B | get(1) = X
```

**Những chỗ đáng chú ý:**

- Vòng lặp `for (Node<E> n = first; n != null; n = n.next)` là cách duyệt chuẩn. Hãy thuộc dòng này.
- Phần lớn các dòng `if` là để xử lý **hai đầu**, nơi không có hàng xóm. Đây cũng là chỗ người viết hay sai nhất.
- `add` và `remove` đều gọi `node(index)` trước. Phần nối chỉ vài phép gán, **phần đi tìm mới tốn thời gian**.

---

## 5. Tốc độ: lý thuyết và thực tế

### 5.1. Bảng lý thuyết

| Thao tác | `ArrayList` | `LinkedList` |
| :--- | :---: | :---: |
| `get(i)`, `set(i, x)` | `O(1)` | `O(n)` |
| Thêm, xóa ở **đầu** | `O(n)` | `O(1)` |
| Thêm, xóa ở **cuối** | `O(1)` khấu hao | `O(1)` |
| `add(i, x)`, `remove(i)` ở giữa | `O(n)` vì phải **dời** | `O(n)` vì phải **đi tìm** |
| Thêm, xóa tại chỗ `ListIterator` đang đứng | `O(n)` | `O(1)` |
| `contains(x)` | `O(n)` | `O(n)` |

Nhìn dòng thứ tư: chen vào giữa thì **cả hai đều là `O(n)`**. Câu "`LinkedList` chèn giữa là `O(1)`" chỉ đúng khi bạn **đã đứng sẵn** ở nút đó.

### 5.2. Vòng lặp get(i) đi bao nhiêu bước?

```java
public class Main {
    static long steps(int n) {
        long total = 0;
        for (int i = 0; i < n; i++) {
            total += Math.min(i, n - 1 - i);     // đi từ đầu gần hơn
        }
        return total;
    }

    public static void main(String[] args) {
        for (int n : new int[]{10, 1_000, 100_000}) {
            System.out.println(n + " elements: get(i) loop = " + steps(n) + " steps, for-each = " + (n - 1) + " steps");
        }
    }
}
```

**Kết quả:**

```text
10 elements: get(i) loop = 20 steps, for-each = 9 steps
1000 elements: get(i) loop = 249500 steps, for-each = 999 steps
100000 elements: get(i) loop = 2499950000 steps, for-each = 99999 steps
```

Mỗi lần `get(i)` là đi lại **từ đầu đoàn tàu**. For-each thì chỉ bước tiếp sang nút kế bên. Với 100.000 phần tử, chênh nhau 25.000 lần.

### 5.3. Đo thật

Danh sách 100.000 số nguyên, đo sau khi chương trình đã chạy nóng máy. Đo trên máy của mình, máy khác sẽ ra con số khác, nhưng ai thắng ai thua thì không đổi:

| Việc | `ArrayList` | `LinkedList` | Ai thắng |
| :--- | ---: | ---: | :--- |
| Duyệt hết bằng for-each | Khoảng 0,5 ms | 2 tới 4 ms | `ArrayList` |
| Duyệt hết bằng `get(i)` | Khoảng 0,5 ms | Khoảng 4.800 ms | `ArrayList`, gần 10.000 lần |
| Chen 10.000 lần vào **chính giữa** | Khoảng 47 ms | Khoảng 1.500 ms | `ArrayList`, hơn 30 lần |
| Thêm 100.000 lần vào **đầu** | Khoảng 440 ms | 2 tới 10 ms | `LinkedList` |
| Xóa hết từ **đầu** | Khoảng 430 ms | Khoảng 1 ms | `LinkedList` |

![So sánh thời gian: LinkedList thua xa ở lấy theo vị trí và chen giữa, thắng ở thêm vào đầu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/04-benchmark.png)

Ba điều rút ra:

1. **Chen vào giữa, `LinkedList` thua**, dù "chen" là thứ nó nổi tiếng. Cả hai đều `O(n)`, nhưng việc dời của mảng nhanh hơn nhiều so với việc đi từng nút.
2. **Lấy theo vị trí trong vòng lặp là thảm họa:** gần 5 giây so với chưa tới 1 mili giây.
3. **`LinkedList` thắng rõ ở đầu danh sách.** Nhưng việc đó `ArrayDeque` làm còn nhanh hơn.

### 5.4. Vì sao cùng O(n) mà chênh nhau nhiều vậy?

**Dời mảng là việc máy tính rất giỏi.** `ArrayList` dời cả khối bộ nhớ một lần, bộ xử lý làm được nhiều ô cùng lúc.

**Đi từng nút là việc máy tính rất dở.** Bộ xử lý có một vùng nhớ đệm nhỏ và cực nhanh. Khi đọc ô 0 của mảng, nó kéo luôn mấy ô kế tiếp vào đệm, nên ô 1, ô 2 có sẵn. Các nút thì nằm rải rác, mỗi bước nhảy có thể phải ra tận bộ nhớ chính để lấy, chậm hơn cả trăm lần.

**Tốn bộ nhớ hơn.** Mỗi phần tử cần một nút riêng, gồm phần đầu đối tượng và ba tham chiếu:

| | Bộ nhớ cho mỗi phần tử (chưa tính đối tượng bên trong) |
| :--- | ---: |
| `ArrayList` | Khoảng 5 byte |
| `LinkedList` | Khoảng 24 byte |

Số này đo với 1 triệu phần tử trên JDK 21, cấu hình mặc định.

---

## 6. Duyệt cho đúng

### 6.1. Đừng dùng get(i)

```java
for (int i = 0; i < list.size(); i++) {      // O(n²) với LinkedList, tuyệt đối tránh
    System.out.println(list.get(i));
}

for (String s : list) {                      // O(n), luôn dùng cách này
    System.out.println(s);
}
```

**Vì sao?** `get(5)` trên `LinkedList` phải đi từ đầu qua từng nút tới nút số 5. Lần sau `get(6)` lại đi **từ đầu** lần nữa. Còn for-each thì giống người đọc sách có kẹp dấu trang: đang ở nút nào, bước tiếp từ nút đó.

### 6.2. Xóa và chen trong lúc duyệt

Đây là chỗ `LinkedList` thật sự `O(1)`: `Iterator` đang **đứng sẵn** ở nút cần sửa nên không phải đi tìm.

```java
import java.util.LinkedList;
import java.util.List;
import java.util.ListIterator;

public class Main {
    public static void main(String[] args) {
        List<Integer> nums = new LinkedList<>(List.of(1, 2, 3, 4, 5));

        ListIterator<Integer> it = nums.listIterator();
        while (it.hasNext()) {
            int x = it.next();
            if (x % 2 == 0) {
                it.remove();                 // tháo toa vừa đi qua
            } else {
                it.add(x * 10);              // móc thêm một toa ngay sau
            }
        }
        System.out.println(nums);
    }
}
```

**Kết quả:**

```text
[1, 10, 3, 30, 5, 50]
```

Xóa một nửa trong 100.000 phần tử bằng `Iterator`: `LinkedList` mất khoảng 2 mili giây, `ArrayList` khoảng 250 mili giây, vì mỗi lần xóa nó phải dồn mảng. Tuy vậy, nếu chỉ cần xóa theo điều kiện thì `ArrayList.removeIf` cũng chỉ mất khoảng 1 mili giây, vì nó dồn một lượt duy nhất.

---

## 7. Dùng làm hàng đợi và ngăn xếp

```java
import java.util.Deque;
import java.util.LinkedList;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {
        Queue<String> queue = new LinkedList<>();      // vào trước ra trước
        queue.offer("An");
        queue.offer("Binh");
        System.out.println(queue.poll() + " " + queue.poll() + " " + queue.poll());

        Deque<String> stack = new LinkedList<>();      // vào sau ra trước
        stack.push("page 1");
        stack.push("page 2");
        System.out.println(stack.pop() + " " + stack.pop());
    }
}
```

**Kết quả:**

```text
An Binh null
page 2 page 1
```

Bạn sẽ gặp `Queue<...> q = new LinkedList<>()` trong rất nhiều bài giải thuật toán. Nó chạy đúng, nhưng `new ArrayDeque<>()` là lựa chọn tốt hơn:

| | `LinkedList` | `ArrayDeque` |
| :--- | :---: | :---: |
| Bên trong | Các nút | Mảng vòng |
| 2 triệu lượt vào và ra, đo thật | 50 tới 60 mili giây | 17 tới 24 mili giây |
| Chứa `null` | Được | Không |
| Lấy, xóa theo vị trí | Được | Không |

`Stack` và `Queue` sẽ được học kỹ ở [bài 5](./05-stack.md) và [bài 6](./06-queue-and-deque.md).

---

## 8. Bốn bài toán phỏng vấn kinh điển

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Các bài này dùng danh sách liên kết **đơn** tự viết, vì `LinkedList` của Java giấu các nút bên trong. Lớp nút chỉ có hai thuộc tính:

```java
class Node {
    int value;
    Node next;
}
```

### 8.1. Ba loại danh sách liên kết

![Liên kết đơn chỉ đi tới, liên kết đôi đi hai chiều, liên kết vòng có nút cuối nối về nút đầu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/04-types.png)

| Loại | Mỗi nút biết | Ưu điểm | Gặp ở |
| :--- | :--- | :--- | :--- |
| Đơn | Nút sau | Gọn nhất | Bài phỏng vấn, các ngăn của `HashMap` |
| Đôi | Nút trước và sau | Đi hai chiều, xóa một nút đang có sẵn là `O(1)` | `LinkedList`, `LinkedHashMap` |
| Vòng | Nút cuối nối về nút đầu | Quay vòng không điểm dừng | Chia lượt chơi, chia thời gian CPU |

### 8.2. Đảo ngược danh sách

**Đề:** biến `1 -> 2 -> 3 -> 4` thành `4 -> 3 -> 2 -> 1`, không tạo danh sách mới.

**Ý tưởng:** đi từng nút, **quay ngược mũi tên** của nó về phía sau lưng. Trước khi quay, phải nhớ nút kế tiếp, nếu không sẽ mất đường đi.

```java
class Node {
    int value;
    Node next;

    Node(int value, Node next) {
        this.value = value;
        this.next = next;
    }

    static String show(Node head) {
        StringBuilder sb = new StringBuilder();
        for (Node n = head; n != null; n = n.next) {
            sb.append(n.value).append(" -> ");
        }
        return sb.append("null").toString();
    }
}

public class Main {
    static Node reverse(Node head) {
        Node prev = null;
        Node current = head;
        while (current != null) {
            Node next = current.next;    // 1. nhớ đường đi tiếp
            current.next = prev;         // 2. quay mũi tên về sau lưng
            prev = current;              // 3. cả hai cùng tiến một bước
            current = next;
        }
        return prev;                     // nút cuối cũ, giờ là nút đầu
    }

    public static void main(String[] args) {
        Node head = new Node(1, new Node(2, new Node(3, new Node(4, null))));
        System.out.println(Node.show(head));
        System.out.println(Node.show(reverse(head)));
    }
}
```

**Kết quả:**

```text
1 -> 2 -> 3 -> 4 -> null
4 -> 3 -> 2 -> 1 -> null
```

![Đảo ngược từng bước: mũi tên của 1, rồi 2, rồi 3, rồi 4 lần lượt quay về phía sau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/04-reverse.png)

Tốc độ `O(n)`, và chỉ cần ba biến. Đây là bài **phải thuộc**.

### 8.3. Tìm nút chính giữa

**Đề:** tìm nút ở giữa mà chỉ đi **một lượt**, không biết trước độ dài.

**Ý tưởng: rùa và thỏ.** Thỏ mỗi lần nhảy hai bước, rùa đi một bước. Thỏ tới đích thì rùa đang ở giữa đường.

```java
class Node {
    int value;
    Node next;

    Node(int value, Node next) {
        this.value = value;
        this.next = next;
    }
}

public class Main {
    static int middle(Node head) {
        Node slow = head;
        Node fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;            // rùa: 1 bước
            fast = fast.next.next;       // thỏ: 2 bước
        }
        return slow.value;
    }

    static Node build(int n) {           // tạo 1 -> 2 -> ... -> n
        Node head = null;
        for (int i = n; i >= 1; i--) {
            head = new Node(i, head);
        }
        return head;
    }

    public static void main(String[] args) {
        System.out.println(middle(build(5)));
        System.out.println(middle(build(6)));    // số chẵn: lấy nút giữa thứ hai
    }
}
```

**Kết quả:**

```text
3
4
```

![Thỏ nhảy hai bước, rùa đi một bước, thỏ tới cuối thì rùa ở giữa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/04-tortoise-hare.png)

### 8.4. Phát hiện vòng

**Đề:** do lỗi, nút cuối trỏ ngược về một nút phía trước, khiến việc duyệt không bao giờ dừng. Làm sao phát hiện?

**Ý tưởng:** vẫn là rùa và thỏ. Trên đường thẳng, thỏ chạy mất hút. Trên **đường vòng**, thỏ sẽ chạy vòng lại và **bắt kịp rùa**.

```java
class Node {
    int value;
    Node next;

    Node(int value) {
        this.value = value;
    }
}

public class Main {
    static boolean hasCycle(Node head) {
        Node slow = head;
        Node fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) {          // so tham chiếu: có đúng là cùng một nút không
                return true;
            }
        }
        return false;                    // thỏ chạy tới cuối đường, không có vòng
    }

    public static void main(String[] args) {
        Node a = new Node(1);
        Node b = new Node(2);
        Node c = new Node(3);
        a.next = b;
        b.next = c;
        System.out.println(hasCycle(a));

        c.next = b;                      // nối ngược, tạo thành vòng
        System.out.println(hasCycle(a));
    }
}
```

**Kết quả:**

```text
false
true
```

![Đường vòng: thỏ chạy nhanh hơn nên sẽ gặp lại rùa trong vòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/04-cycle.png)

Ở đây `==` là **đúng**, vì ta hỏi "có phải cùng một nút không", không hỏi "giá trị có bằng nhau không".

### 8.5. Gộp hai danh sách đã sắp xếp

**Ý tưởng:** giống [bài List, mục 9.5](./02-list.md#95-gộp-hai-danh-sách-đã-sắp-xếp), nhưng không chép gì cả, chỉ **nối lại** các nút có sẵn. Mẹo hay: dùng một **nút giả** ở đầu để khỏi xử lý riêng nút đầu tiên.

```java
class Node {
    int value;
    Node next;

    Node(int value, Node next) {
        this.value = value;
        this.next = next;
    }
}

public class Main {
    static Node merge(Node a, Node b) {
        Node dummy = new Node(0, null);      // nút giả, chỉ để có chỗ bám
        Node tail = dummy;
        while (a != null && b != null) {
            if (a.value <= b.value) {
                tail.next = a;
                a = a.next;
            } else {
                tail.next = b;
                b = b.next;
            }
            tail = tail.next;
        }
        tail.next = (a != null) ? a : b;     // nối nguyên phần còn lại, không cần lặp
        return dummy.next;                   // bỏ nút giả
    }

    public static void main(String[] args) {
        Node a = new Node(1, new Node(4, new Node(9, null)));
        Node b = new Node(2, new Node(3, new Node(10, null)));
        for (Node n = merge(a, b); n != null; n = n.next) {
            System.out.print(n.value + " ");
        }
        System.out.println();
    }
}
```

**Kết quả:**

```text
1 2 3 4 9 10
```

| Bài toán | Kỹ thuật cần nhớ |
| :--- | :--- |
| Đảo ngược | Ba biến `prev`, `current`, `next` |
| Tìm giữa, phát hiện vòng | Rùa và thỏ |
| Gộp, và mọi bài phải dựng danh sách mới | Nút giả (`dummy`) |

---

## 9. ArrayList hay LinkedList?

| Tình huống | Nên dùng |
| :--- | :--- |
| Không chắc | `ArrayList` |
| Lấy theo vị trí | `ArrayList` |
| Duyệt là chính | `ArrayList` |
| Thêm, xóa ở cuối | `ArrayList` |
| Thêm, xóa ở **hai đầu** | `ArrayDeque` |
| Hàng đợi, ngăn xếp | `ArrayDeque` |
| Xóa nhiều phần tử theo điều kiện | `ArrayList` với `removeIf` |
| Vừa duyệt bằng `ListIterator` vừa chen, xóa rất nhiều, danh sách rất dài | `LinkedList` |

![Cần thêm bớt ở hai đầu thì ArrayDeque, còn lại gần như luôn là ArrayList, LinkedList chỉ cho trường hợp hiếm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/04-choose.png)

Vậy học `LinkedList` để làm gì? Vì **ý tưởng "các nút móc vào nhau"** có mặt khắp nơi: các ngăn của `HashMap`, thứ tự của `LinkedHashMap`, cây, đồ thị, và undo log của [MySQL](../../database/sql/08-transactions.md). Hiểu nút là mở được cửa vào tất cả những thứ đó.

> [!TIP]
> **Khi phỏng vấn được hỏi "khi nào dùng LinkedList?"**, câu trả lời gây ấn tượng tốt là: *"Về lý thuyết là khi thêm, xóa nhiều ở đầu, hoặc tại vị trí iterator đang đứng. Thực tế em hầu như luôn dùng `ArrayList`, còn cần hai đầu thì dùng `ArrayDeque`, vì các nút nằm rải rác nên tận dụng bộ nhớ đệm kém và tốn bộ nhớ hơn."*

---

## 10. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 10.1. remove() không tham số

```java
import java.util.LinkedList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        LinkedList<Integer> list = new LinkedList<>(List.of(3, 1, 2));
        list.remove();
        list.remove(1);
        list.push(9);
        System.out.println(list);
    }
}
```

**Kết quả:**

```text
[9, 1]
```

`remove()` xóa phần tử **đầu**, còn `[1, 2]`. `remove(1)` xóa theo **vị trí** 1, còn `[1]`. `push` thêm vào **đầu**.

### 10.2. null trong hàng đợi

```java
import java.util.LinkedList;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {
        Queue<String> q = new LinkedList<>();
        q.offer("A");
        q.offer(null);
        q.offer("B");
        int served = 0;
        while (q.poll() != null) {
            served++;
        }
        System.out.println(served + " served, " + q.size() + " left");
    }
}
```

**Kết quả:**

```text
1 served, 1 left
```

`poll()` trả về `null` khi hàng đợi rỗng, nhưng ở đây `null` lại là một **phần tử thật**. Vòng lặp tưởng đã hết và bỏ sót `B`. Đây là lý do `ArrayDeque` cấm `null`.

### 10.3. Mất đuôi

```java
class Node {
    int value;
    Node next;

    Node(int value) {
        this.value = value;
    }
}

public class Main {
    public static void main(String[] args) {
        Node a = new Node(1);
        a.next = new Node(2);
        a.next.next = new Node(3);

        Node x = new Node(99);
        a.next = x;                  // nối sai thứ tự
        x.next = a.next;

        Node n = a;
        for (int i = 0; i < 5; i++) {
            System.out.print(n.value + " ");
            n = n.next;
        }
        System.out.println();
    }
}
```

**Kết quả:**

```text
1 99 99 99 99
```

Sau `a.next = x`, thì `a.next` **chính là** `x`. Dòng tiếp theo trở thành `x.next = x`, nút trỏ vào chính nó. Nút 2 và 3 biến mất, và việc duyệt không bao giờ dừng. Đúng ra phải viết `x.next = a.next;` **trước**.

---

## 11. Ví dụ tổng hợp: nút lùi và tiến của trình duyệt

**Yêu cầu:**

- Mở trang mới thì thêm vào sau trang hiện tại.
- Bấm lùi, bấm tiến để di chuyển qua lại. Hết đường thì đứng yên.
- Đang ở giữa lịch sử mà mở trang mới thì **các trang phía trước mặt bị bỏ đi**, giống trình duyệt thật.

Mỗi trang cần biết trang trước và trang sau. Đó chính là một nút của danh sách liên kết đôi:

```java
class BrowserHistory {
    private static class Page {
        final String url;
        Page prev;
        Page next;

        Page(String url) {
            this.url = url;
        }
    }

    private Page current;

    BrowserHistory(String home) {
        current = new Page(home);
    }

    void visit(String url) {
        Page p = new Page(url);
        p.prev = current;
        current.next = p;            // các trang phía trước mặt cũ bị bỏ, không ai trỏ tới nữa
        current = p;
    }

    boolean back() {
        if (current.prev == null) {
            return false;
        }
        current = current.prev;
        return true;
    }

    boolean forward() {
        if (current.next == null) {
            return false;
        }
        current = current.next;
        return true;
    }

    void print(String action) {
        Page p = current;
        while (p.prev != null) {     // đi về trang đầu tiên
            p = p.prev;
        }
        StringBuilder sb = new StringBuilder();
        for (; p != null; p = p.next) {
            sb.append(p == current ? "[" + p.url + "]" : p.url);
            sb.append(p.next == null ? "" : " - ");
        }
        System.out.println(action + ": " + sb);
    }
}

public class Main {
    public static void main(String[] args) {
        BrowserHistory h = new BrowserHistory("home");
        h.visit("news");
        h.visit("sports");
        h.visit("football");
        h.print("visit x3   ");

        h.back();
        h.back();
        h.print("back x2    ");

        h.forward();
        h.print("forward    ");

        h.visit("music");
        h.print("visit music");

        System.out.println("forward possible: " + h.forward());
        h.back();
        h.back();
        h.back();
        System.out.println("back possible: " + h.back());
        h.print("at the start");
    }
}
```

**Kết quả:**

```text
visit x3   : home - news - sports - [football]
back x2    : home - [news] - sports - football
forward    : home - news - [sports] - football
visit music: home - news - sports - [music]
forward possible: false
back possible: false
at the start: [home] - news - sports - music
```

![Đang ở sports mà mở music: sports nối sang music, football không còn ai trỏ tới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/04-browser.png)

**Nhìn lại:**

- `visit` cắt bỏ cả đoạn phía trước chỉ bằng **một phép gán** `current.next = p`, dù đoạn đó dài bao nhiêu.
- Chương trình không bao giờ cần "trang thứ mấy", chỉ cần đi sang bên cạnh. Đó là dấu hiệu danh sách liên kết hợp với bài này.
- Không dùng `LinkedList` của Java vì nó không cho giữ một nút để đứng đó. Khi cần **đứng tại một nút**, ta tự viết nút, hoặc dùng hai ngăn xếp: một cho phía sau, một cho phía trước.

**Tự thử thêm:** giới hạn lịch sử tối đa 50 trang, và viết lại chương trình bằng hai `ArrayDeque`.

---

## 12. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Duyệt `LinkedList` bằng `get(i)` | `O(n²)`. Dùng for-each |
| 2 | Tin rằng chen giữa là `O(1)` | Phải đi tìm trước, `O(n)` |
| 3 | Chọn `LinkedList` "vì hay thêm, xóa" | Thường chậm hơn `ArrayList`. Hãy đo |
| 4 | `removeFirst()` khi có thể rỗng | `NoSuchElementException`. Dùng `pollFirst()` |
| 5 | Bỏ `null` vào hàng đợi | Không phân biệt được với "đã hết" |
| 6 | Khai báo `List<...> l = new LinkedList<>()` rồi gọi `pollFirst()` | Lỗi biên dịch. Khai báo bằng `Deque` |
| 7 | Đổi mũi tên cũ trước khi ghi nhớ phần sau | Mất cả đuôi danh sách |
| 8 | Quên trường hợp nút đầu, nút cuối, danh sách rỗng | `NullPointerException` |
| 9 | `while (fast.next != null)` mà không kiểm tra `fast` | `NullPointerException` khi số nút chẵn |
| 10 | Dùng `new LinkedList<>()` làm hàng đợi trong code mới | Chạy đúng, nhưng `ArrayDeque` nhanh và gọn hơn |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - `LinkedList` là danh sách liên kết **đôi**: mỗi nút giữ `item`, `next`, `prev`. Danh sách giữ `first`, `last`, `size`.
> - Cài đặt **cả `List` và `Deque`**.
> - Hai đầu là `O(1)`. `get(i)` là `O(n)`, đi từ đầu gần hơn.
> - Chen, xóa ở giữa: **nối thì `O(1)`, tìm tới nơi thì `O(n)`**.
> - Đừng duyệt bằng `get(i)`. Dùng for-each hoặc `Iterator`.
> - `getFirst`, `removeFirst` ném lỗi khi rỗng. `peekFirst`, `pollFirst` trả về `null`.
> - Đo thật: `ArrayList` thắng gần như mọi mặt, trừ thêm và xóa ở **đầu**. Việc đó thì `ArrayDeque` tốt hơn cả.
> - Lý do: nút nằm rải rác nên tận dụng bộ nhớ đệm kém, và tốn khoảng 24 byte mỗi phần tử.
> - Khi nối: nối **nút mới trước**, đổi nút cũ sau.
> - Phỏng vấn: ba biến để đảo ngược, rùa và thỏ để tìm giữa và phát hiện vòng, nút giả để gộp.

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 14.1. Dễ: Bao nhiêu bước?

Một `LinkedList` có 1.000 phần tử, đánh số từ 0. Mỗi thao tác sau phải đi qua khoảng bao nhiêu nút? Nhớ rằng nó chọn đi từ đầu gần hơn.

1. `getFirst()`
2. `get(10)`
3. `get(990)`
4. `get(500)`
5. `addLast(x)`
6. `contains(x)` khi `x` không có trong danh sách

<details>
<summary><b>Gợi ý</b></summary>

Danh sách có con trỏ sẵn tới nút đầu và nút cuối. `get(i)` so `i` với một nửa số phần tử để chọn hướng đi.

</details>

<details>
<summary><b>Lời giải</b></summary>

| Thao tác | Số nút đi qua | Vì sao |
| :--- | ---: | :--- |
| `getFirst()` | 1 | Có sẵn con trỏ đầu |
| `get(10)` | Khoảng 10 | Đi từ đầu |
| `get(990)` | Khoảng 10 | Đi ngược từ cuối |
| `get(500)` | Khoảng 500 | Ngay giữa, xa nhất |
| `addLast(x)` | 1 | Có sẵn con trỏ cuối |
| `contains(x)` | 1.000 | Phải xem hết mới dám nói "không có" |

`ArrayList` làm `get(500)` trong **một** bước. Đây là lý do không nên chạy vòng lặp `get(i)` trên `LinkedList`.

</details>

### 14.2. Vừa: Xóa mọi nút mang giá trị cho trước

Cho danh sách liên kết **đơn** với lớp `Node` như dưới. Viết `removeAll(Node head, int value)` xóa mọi nút có giá trị `value` và trả về nút đầu mới. Chú ý: nút đầu cũng có thể bị xóa.

```java
class Node {
    int value;
    Node next;

    Node(int value, Node next) {
        this.value = value;
        this.next = next;
    }
}
```

**Kết quả cần in ra** khi xóa số 1 khỏi `1 -> 1 -> 2 -> 1 -> 3`:

```text
2 -> 3
```

<details>
<summary><b>Gợi ý</b></summary>

Đặt một **nút giả** đứng trước nút đầu. Nhờ nó, nút đầu cũng có nút đứng trước như mọi nút khác, và không cần viết trường hợp riêng. Muốn xóa nút sau `current` thì cho `current.next = current.next.next`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
class Node {
    int value;
    Node next;

    Node(int value, Node next) {
        this.value = value;
        this.next = next;
    }
}

public class Main {
    static Node removeAll(Node head, int value) {
        Node dummy = new Node(0, head);
        Node current = dummy;
        while (current.next != null) {
            if (current.next.value == value) {
                current.next = current.next.next;    // bỏ qua nút này, chưa bước tới
            } else {
                current = current.next;
            }
        }
        return dummy.next;
    }

    static String text(Node head) {
        StringBuilder sb = new StringBuilder();
        for (Node n = head; n != null; n = n.next) {
            sb.append(n.value).append(n.next == null ? "" : " -> ");
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        Node head = new Node(1, new Node(1, new Node(2, new Node(1, new Node(3, null)))));
        System.out.println(text(removeAll(head, 1)));
    }
}
```

Lỗi hay gặp nhất: xóa xong vẫn bước tới luôn. Khi hai số 1 đứng cạnh nhau thì số thứ hai bị bỏ sót.

</details>

### 14.3. Khó: Danh sách có đối xứng không?

Kiểm tra một danh sách liên kết đơn đọc xuôi và đọc ngược có giống nhau không, **không** dùng thêm mảng hay danh sách nào. Đây là bài ghép ba bài toán đã học ở [mục 8](#8-bốn-bài-toán-phỏng-vấn-kinh-điển).

**Kết quả cần in ra** cho `1 2 3 2 1`, `1 2 2 1`, `1 2 3`:

```text
true
true
false
```

<details>
<summary><b>Gợi ý</b></summary>

Ba bước: tìm nút giữa bằng con trỏ chậm và nhanh, đảo ngược nửa sau, rồi đi song song từ hai đầu để so.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
class Node {
    int value;
    Node next;

    Node(int value) {
        this.value = value;
    }
}

public class Main {
    static boolean isPalindrome(Node head) {
        Node slow = head;                         // bước 1: tìm giữa
        Node fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }

        Node back = null;                         // bước 2: đảo nửa sau
        while (slow != null) {
            Node next = slow.next;
            slow.next = back;
            back = slow;
            slow = next;
        }

        for (Node front = head; back != null; front = front.next, back = back.next) {   // bước 3: so
            if (front.value != back.value) {
                return false;
            }
        }
        return true;
    }

    static Node of(int... values) {
        Node dummy = new Node(0);
        Node tail = dummy;
        for (int v : values) {
            tail.next = new Node(v);
            tail = tail.next;
        }
        return dummy.next;
    }

    public static void main(String[] args) {
        System.out.println(isPalindrome(of(1, 2, 3, 2, 1)));
        System.out.println(isPalindrome(of(1, 2, 2, 1)));
        System.out.println(isPalindrome(of(1, 2, 3)));
    }
}
```

Tốc độ `O(n)` và chỉ dùng vài biến. Cái giá là danh sách gốc đã bị đổi: nửa sau đang quay ngược. Khi phỏng vấn, hãy nói ra điều này và đề nghị đảo lại nếu người gọi còn cần dùng danh sách.

</details>

---

## 15. Câu hỏi ôn tập

### Cấu tạo

<details>
<summary><b>Câu 1:</b> <code>LinkedList</code> lưu dữ liệu thế nào?</summary>

Mỗi phần tử nằm trong một nút riêng gồm dữ liệu và hai tham chiếu `next`, `prev`. Danh sách giữ tham chiếu tới nút đầu, nút cuối và số phần tử.

</details>

<details>
<summary><b>Câu 2:</b> Liên kết đơn và liên kết đôi khác nhau thế nào? Java dùng loại nào?</summary>

Liên kết đơn chỉ biết nút sau. Liên kết đôi biết cả nút trước. `LinkedList` của Java là liên kết đôi.

</details>

<details>
<summary><b>Câu 3:</b> <code>LinkedList</code> có sức chứa (capacity) không?</summary>

Không. Thêm phần tử nào thì tạo nút đó, không có mảng dự trữ và không bao giờ phải chép sang chỗ lớn hơn.

</details>

<details>
<summary><b>Câu 4:</b> <code>LinkedList</code> cài đặt những interface chính nào?</summary>

`List` và `Deque` (qua đó cũng là `Queue`). Vì vậy dùng được như danh sách, hàng đợi và ngăn xếp.

</details>

<details>
<summary><b>Câu 5:</b> <code>prev</code> của nút đầu và <code>next</code> của nút cuối bằng gì?</summary>

Bằng `null`, vì không còn nút nào ở phía đó. Nhờ dấu hiệu này mà vòng lặp biết đã đi hết. Danh sách chỉ có một nút thì cả hai đều là `null`.

</details>

### Thao tác

<details>
<summary><b>Câu 6:</b> <code>removeFirst()</code> và <code>pollFirst()</code> khác nhau thế nào?</summary>

Chỉ khác khi danh sách rỗng: `removeFirst` ném `NoSuchElementException`, `pollFirst` trả về `null`.

</details>

<details>
<summary><b>Câu 7:</b> <code>peekFirst()</code> có làm thay đổi danh sách không?</summary>

Không, chỉ xem phần tử đầu. `pollFirst()` mới lấy ra. Tương tự, `getFirst()` cũng chỉ xem, nhưng ném lỗi khi danh sách rỗng thay vì trả về `null`.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao không nên bỏ <code>null</code> vào <code>LinkedList</code> khi dùng làm hàng đợi?</summary>

Vì `poll()` trả về `null` để báo rỗng. Có phần tử `null` thật thì không phân biệt được.

</details>

<details>
<summary><b>Câu 9:</b> Khai báo <code>List&lt;String&gt; a = new LinkedList&lt;&gt;()</code> thì gọi <code>a.pollFirst()</code> được không?</summary>

Không, lỗi biên dịch, vì `List` không có `pollFirst`. Khai báo bằng `Deque<String>` hoặc `LinkedList<String>`.

</details>

### Tốc độ

<details>
<summary><b>Câu 10:</b> <code>get(i)</code> của <code>LinkedList</code> hoạt động thế nào? Tốc độ?</summary>

Đi từng nút từ đầu gần hơn: nửa đầu thì đi từ `first`, nửa sau thì đi ngược từ `last`. Tốc độ `O(n)`, chậm nhất ở chính giữa.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao duyệt <code>LinkedList</code> bằng <code>for (int i...) get(i)</code> rất chậm?</summary>

Mỗi lần `get(i)` phải đi lại từ một đầu, tổng cộng `O(n²)`. For-each chỉ bước sang nút kế tiếp nên là `O(n)`.

</details>

<details>
<summary><b>Câu 12:</b> "Chèn vào giữa <code>LinkedList</code> là <code>O(1)</code>", đúng hay sai?</summary>

Chỉ đúng khi đã đứng sẵn tại nút đó, ví dụ bằng `ListIterator`. Gọi `add(i, x)` thì phải đi tìm trước, nên là `O(n)`.

</details>

<details>
<summary><b>Câu 13:</b> Cùng là <code>O(n)</code>, vì sao chen giữa <code>ArrayList</code> thường nhanh hơn <code>LinkedList</code>?</summary>

`ArrayList` dời cả khối bộ nhớ liền nhau, bộ xử lý làm rất nhanh. `LinkedList` phải nhảy qua các nút nằm rải rác, tận dụng bộ nhớ đệm kém.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao <code>LinkedList</code> tốn bộ nhớ hơn?</summary>

Mỗi phần tử cần một đối tượng nút riêng với phần đầu và ba tham chiếu, khoảng 24 byte, so với khoảng 4 tới 6 byte cho một ô của `ArrayList`.

</details>

<details>
<summary><b>Câu 15:</b> Thao tác nào <code>LinkedList</code> thật sự nhanh hơn <code>ArrayList</code>?</summary>

Thêm, xóa ở đầu danh sách, và thêm, xóa tại chỗ `ListIterator` đang đứng.

</details>

### Lựa chọn

<details>
<summary><b>Câu 16:</b> Khi nào nên dùng <code>LinkedList</code>?</summary>

Hiếm khi: danh sách rất dài mà vừa duyệt bằng `ListIterator` vừa chen, xóa rất nhiều. Các trường hợp khác dùng `ArrayList`, cần hai đầu thì dùng `ArrayDeque`.

</details>

<details>
<summary><b>Câu 17:</b> Làm hàng đợi thì chọn <code>LinkedList</code> hay <code>ArrayDeque</code>?</summary>

`ArrayDeque`: nhanh hơn, tốn ít bộ nhớ hơn, và cấm `null` nên tránh được lỗi. `LinkedList` chỉ cần khi phải chứa `null` hoặc truy cập theo vị trí.

</details>

<details>
<summary><b>Câu 18:</b> Phần lớn thời gian không dùng <code>LinkedList</code>, vậy học nó để làm gì?</summary>

Vì cấu trúc nút là nền tảng của `HashMap`, `LinkedHashMap`, cây và đồ thị, và bài toán danh sách liên kết rất hay gặp khi phỏng vấn.

</details>

<details>
<summary><b>Câu 19:</b> <code>LinkedList</code> có an toàn khi nhiều luồng cùng dùng không?</summary>

Không. Khi cần hàng đợi nhiều luồng thì dùng `ConcurrentLinkedQueue` hoặc các loại `BlockingQueue`.

</details>

### Nối nút

<details>
<summary><b>Câu 20:</b> Chen nút <code>x</code> vào sau nút <code>a</code> trong danh sách đơn. Viết hai dòng theo đúng thứ tự.</summary>

`x.next = a.next;` rồi `a.next = x;`. Làm ngược lại thì `x` trỏ vào chính nó và mất phần đuôi.

</details>

<details>
<summary><b>Câu 21:</b> Xóa nút đứng ngay sau nút <code>a</code> trong danh sách đơn?</summary>

`a.next = a.next.next;`, sau khi kiểm tra `a.next` khác `null`.

</details>

<details>
<summary><b>Câu 22:</b> Có sẵn một nút, xóa nó khỏi danh sách đôi là bao nhiêu bước?</summary>

`O(1)`: cho nút trước và nút sau nối thẳng với nhau. Danh sách đơn thì phải đi từ đầu để tìm nút đứng trước, `O(n)`.

</details>

<details>
<summary><b>Câu 23:</b> Những trường hợp biên nào phải thử khi viết code danh sách liên kết?</summary>

Danh sách rỗng, chỉ có một nút, thao tác ở nút đầu, và thao tác ở nút cuối.

</details>

### Bài toán phỏng vấn

<details>
<summary><b>Câu 24:</b> Đảo ngược danh sách đơn cần những biến nào? Mỗi vòng làm gì?</summary>

`prev`, `current`, `next`. Mỗi vòng: nhớ `next = current.next`, quay `current.next = prev`, rồi tiến `prev = current`, `current = next`. Cuối cùng trả về `prev`.

</details>

<details>
<summary><b>Câu 25:</b> Tìm nút giữa trong một lượt duyệt?</summary>

Hai con trỏ: `slow` đi một bước, `fast` đi hai bước. Khi `fast` tới cuối thì `slow` ở giữa.

</details>

<details>
<summary><b>Câu 26:</b> Điều kiện vòng lặp của rùa và thỏ là gì, vì sao phải kiểm tra cả hai?</summary>

`fast != null && fast.next != null`. Số nút lẻ thì `fast` dừng ở nút cuối, số nút chẵn thì `fast` thành `null`. Thiếu một điều kiện là có thể gặp `NullPointerException`.

</details>

<details>
<summary><b>Câu 27:</b> Phát hiện danh sách có vòng bằng cách nào mà không tốn thêm bộ nhớ?</summary>

Rùa và thỏ: nếu có vòng thì `fast` sẽ gặp lại `slow`. Nếu `fast` tới `null` thì không có vòng. Cách khác là ghi các nút đã qua vào `HashSet`, nhưng tốn `O(n)` bộ nhớ.

</details>

<details>
<summary><b>Câu 28:</b> Khi phát hiện vòng, vì sao so nút bằng <code>==</code> chứ không dùng <code>equals</code>?</summary>

Vì cần biết có phải cùng một nút hay không. Hai nút khác nhau có thể chứa giá trị bằng nhau.

</details>

<details>
<summary><b>Câu 29:</b> Nút giả (<code>dummy</code>) dùng để làm gì?</summary>

Để danh sách kết quả lúc nào cũng có sẵn một nút để nối vào, khỏi phải viết riêng trường hợp nút đầu tiên. Kết quả thật là `dummy.next`.

</details>

<details>
<summary><b>Câu 30:</b> Tìm nút thứ <code>k</code> tính từ cuối trong một lượt duyệt?</summary>

Cho con trỏ thứ nhất đi trước `k` bước, rồi cả hai cùng đi. Khi con trỏ thứ nhất tới `null` thì con trỏ thứ hai ở đúng nút cần tìm.

</details>

---

| [« Bài 3: Danh sách mảng (ArrayList)](./03-array-list.md) | [Về đầu trang](#bài-4-danh-sách-liên-kết-linkedlist) | [Bài 5: Ngăn xếp (Stack) »](./05-stack.md) |
| :--- | :---: | ---: |
