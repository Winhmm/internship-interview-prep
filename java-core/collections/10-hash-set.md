# Bài 10: Tập hợp băm (HashSet)

> **Java Core · Collections · Bài 10/17**
>
> Một triệu phần tử, hỏi "có X không?", trả lời gần như tức thì. `HashSet` làm được điều đó mà không cần sắp xếp gì cả. Bài này đi vào bên trong: các **ngăn**, cách biến một mã băm thành số ngăn, chuyện gì xảy ra khi hai phần tử tranh một ngăn, và `HashSet` tự lớn lên ra sao. Hiểu bài này là đã hiểu quá nửa `HashMap`, lớp bị hỏi nhiều nhất khi phỏng vấn Java.

**Sau bài này bạn sẽ nắm được:**

- [x] Vì sao `HashSet` tìm nhanh mà không cần sắp xếp
- [x] Tính được một phần tử nằm ở ngăn nào
- [x] Va chạm được xử lý bằng danh sách nối, rồi bằng cây
- [x] Load factor là gì, khi nào bảng tăng gấp đôi
- [x] Vì sao thứ tự trông lộn xộn, và đôi khi lại trông có vẻ ngay ngắn
- [x] Tự viết một `HashSet` thu nhỏ
- [x] Đặt sức chứa ban đầu cho đúng

**Bản đồ bài học:**

```mermaid
mindmap
  root((HashSet))
    Bên trong
      Là một HashMap
      Bảng các ngăn
    Tìm ngăn
      hashCode
      Trộn bit
      Lấy phần dư
    Va chạm
      Danh sách nối
      Thành cây
    Lớn lên
      Load factor 0.75
      Gấp đôi
      Chia lại ngăn
    Thứ tự
      Theo ngăn
      Có thể đổi
    Tốc độ
      O 1 trung bình
      Tốn bộ nhớ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ quy trình ba bước: **mã băm, số ngăn, so `equals`**. Thêm, tìm, xóa đều bắt đầu bằng ba bước này.
> 2. Khi dạy, vẽ 8 ngăn lên bảng. Mỗi học sinh lấy **ngày sinh chia 8 lấy dư** rồi đứng vào ngăn của mình. Sau đó hỏi: "tìm bạn sinh ngày 21 thì phải nhìn mấy ngăn?".
> 3. Cho chạy [mục 5.1](#51-trông-có-vẻ-ngay-ngắn) để phá niềm tin "em thấy `HashSet` có sắp xếp mà thầy".

> [!NOTE]
> **Kiến thức cần có trước:** [Set](./09-set.md), và đặc biệt là [equals, hashCode](./08-equals-and-hash-code.md). Chưa đọc bài 8 thì hãy đọc trước.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [HashSet là gì?](#1-hashset-là-gì)
2. [Sự thật: HashSet là một HashMap](#2-sự-thật-hashset-là-một-hashmap)
3. [Các ngăn hoạt động thế nào?](#3-các-ngăn-hoạt-động-thế-nào)
4. [HashSet lớn lên thế nào?](#4-hashset-lớn-lên-thế-nào)
5. [Chuyện thứ tự](#5-chuyện-thứ-tự)
6. [Tự viết một HashSet thu nhỏ](#6-tự-viết-một-hashset-thu-nhỏ)
7. [Tốc độ và bộ nhớ](#7-tốc-độ-và-bộ-nhớ)
8. [Dùng cho đúng](#8-dùng-cho-đúng)
9. [Bài toán](#9-bài-toán)
10. [Những chi tiết hay bị hỏi](#10-những-chi-tiết-hay-bị-hỏi)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Ví dụ tổng hợp: kiểm tra chính tả](#12-ví-dụ-tổng-hợp-kiểm-tra-chính-tả)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Nhà thuốc đầu ngõ có một chiếc tủ nhiều ngăn kéo. Cô dược sĩ xếp thuốc theo một quy tắc cố định, chỉ cần nghe tên là **tính ra ngay số ngăn**. Bạn hỏi "Panadol", cô không tìm khắp tủ, cô kéo thẳng ngăn số 6, nhìn qua hai ba hộp trong đó và đưa cho bạn.

Hộp nào rơi vào ngăn nào nhìn từ ngoài thì **chẳng theo thứ tự gì**: thuốc ho nằm cạnh băng cá nhân. Nhưng cô không cần thứ tự, cô chỉ cần **quy tắc**.

Rồi nhà thuốc nhập thêm hàng. Mỗi ngăn giờ có hai chục hộp, kéo ra phải bới. Cô mua một chiếc tủ **nhiều ngăn gấp đôi** và xếp lại toàn bộ. Mất một buổi chiều, nhưng sau đó mỗi ngăn lại chỉ còn vài hộp.

Đó là toàn bộ câu chuyện của `HashSet`: quy tắc tính số ngăn, vài phần tử trong mỗi ngăn, và đổi tủ to hơn khi các ngăn bắt đầu chật.

![Tủ thuốc nhiều ngăn: nghe tên là tính ra số ngăn, ngăn chật thì đổi tủ nhiều ngăn gấp đôi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/10-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Bảng băm (hash table)** | Mảng gồm nhiều ngăn, tìm ngăn bằng mã băm | Chiếc tủ thuốc |
| **Ngăn (bucket)** | Một ô của bảng, chứa vài phần tử | Một ngăn kéo |
| **Mã băm (hash code)** | Số `int` rút gọn từ nội dung | Quy tắc của cô dược sĩ |
| **Va chạm (collision)** | Hai phần tử khác nhau vào cùng một ngăn | Hai loại thuốc chung ngăn |
| **Sức chứa (capacity)** | Số ngăn của bảng | Số ngăn kéo của tủ |
| **Load factor** | Mức đầy cho phép trước khi đổi bảng, mặc định 0,75 | "Tủ đầy ba phần tư là phải mua tủ mới" |
| **Chia lại (rehash, resize)** | Tạo bảng gấp đôi rồi xếp lại mọi phần tử | Chuyển thuốc sang tủ mới |
| **Trộn bit** | Xáo các bit để các ngăn được dùng đều hơn | Xào bài trước khi chia |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1, 3.2, 5, 8 | Hiểu các ngăn, biết vì sao không có thứ tự |
| **Lần hai** | 3.3, 4, 6, 7, 9, 12 | Hiểu cách lớn lên, tự viết được |
| **Khi ôn phỏng vấn** | 10, 11 | Trả lời câu hỏi sâu và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. HashSet là gì?

### 1.1. Đặc điểm

| Đặc điểm | |
| :--- | :--- |
| Phần tử trùng | Không |
| Thứ tự | Không hứa gì, và có thể thay đổi |
| `add`, `contains`, `remove` | `O(1)` trung bình |
| `null` | Được một |
| Phần tử cần có | `equals` và `hashCode` đúng |
| An toàn khi nhiều luồng cùng sửa | Không |

### 1.2. Cách tạo

```java
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<String> empty = new HashSet<>();
        Set<String> copied = new HashSet<>(List.of("a", "b", "a"));   // tự bỏ trùng
        Set<String> planned = HashSet.newHashSet(1000);               // sắp chứa khoảng 1000 phần tử

        System.out.println(empty.size() + " " + copied.size() + " " + planned.size());
    }
}
```

**Kết quả:**

```text
0 2 0
```

`HashSet.newHashSet(n)` có từ Java 19, xem [mục 4.3](#43-đặt-trước-sức-chứa).

---

## 2. Sự thật: HashSet là một HashMap

Mở mã nguồn của JDK ra, `HashSet` ngắn đến bất ngờ:

```java
public class HashSet<E> {
    private HashMap<E, Object> map;
    private static final Object PRESENT = new Object();   // một giá trị giả, dùng chung

    public boolean add(E e) {
        return map.put(e, PRESENT) == null;               // null: trước đó chưa có khóa này
    }

    public boolean contains(Object o) {
        return map.containsKey(o);
    }

    public boolean remove(Object o) {
        return map.remove(o) == PRESENT;
    }
}
```

![HashSet bọc một HashMap, phần tử làm khóa, mọi khóa dùng chung một giá trị giả PRESENT](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/10-inside-map.png)

Phần tử của `HashSet` là **khóa** của một `HashMap` bên trong, còn giá trị là một đối tượng giả không ai dùng tới. Khóa của `Map` không được trùng, nên phần tử của `Set` cũng không trùng.

Đây là ví dụ đẹp về [composition](../oop/03-inheritance.md#112-composition-có-một-thay-vì-là-một): không viết lại gì, chỉ **có một** `HashMap` và nhờ nó làm việc. Vì vậy, mọi điều nói về "ngăn" trong bài này cũng đúng cho `HashMap`.

---

## 3. Các ngăn hoạt động thế nào?

### 3.1. Từ phần tử tới số ngăn

Bảng bên trong là một mảng, ban đầu có **16 ngăn**. Ba bước để biết phần tử vào ngăn nào:

![tea có hashCode 114704, trộn bit, lấy 4 bit cuối, ra số ngăn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/10-index.png)

1. Gọi `hashCode()`, được một số `int` bất kỳ.
2. **Trộn bit**: `h ^ (h >>> 16)`, để nửa trên của số cũng góp phần quyết định.
3. Lấy số ngăn: `h & (n - 1)`, với `n` là số ngăn. Khi `n` là lũy thừa của 2, phép này giống hệt chia lấy dư `h % n` cho số không âm, nhưng nhanh hơn và không bao giờ ra số âm.

```java
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class Main {
    static int bucket(Object o, int n) {
        int h = o.hashCode();
        h = h ^ (h >>> 16);              // trộn bit, đúng như HashMap làm
        return h & (n - 1);
    }

    public static void main(String[] args) {
        List<String> words = List.of("tea", "milk", "latte", "cola", "soda");
        for (String w : words) {
            System.out.println(w + " hashCode " + w.hashCode() + " -> bucket " + bucket(w, 16));
        }
        System.out.println(new HashSet<>(words));
    }
}
```

**Kết quả:**

```text
tea hashCode 114704 -> bucket 1
milk hashCode 3351579 -> bucket 8
latte hashCode 102745168 -> bucket 15
cola hashCode 3059425 -> bucket 15
soda hashCode 3535833 -> bucket 12
[tea, milk, soda, latte, cola]
```

Nhìn dòng cuối: `HashSet` in ra **đúng theo thứ tự số ngăn** từ nhỏ tới lớn. "Lộn xộn" không phải là ngẫu nhiên, nó chỉ là một thứ tự mà bạn không chọn.

### 3.2. Thêm một phần tử

![Thêm từng từ: tính ngăn, ngăn trống thì đặt vào, có người thì so equals](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/10-add-flow.png)

1. Tính số ngăn.
2. Ngăn **trống**: đặt vào, trả về `true`.
3. Ngăn **đã có người**: so với từng người trong ngăn. Có ai bằng thì bỏ qua, trả về `false`. Không ai bằng thì nối thêm vào cuối, trả về `true`.

`contains` và `remove` cũng đi đúng con đường này: tới ngăn, so trong ngăn, xong.

> [!NOTE]
> Trước khi gọi `equals`, `HashMap` so **mã băm** đã lưu sẵn trong từng nút. Mã khác nhau thì chắc chắn không bằng, khỏi gọi `equals`. Đó là lý do ở [bài 8, mục 5.3](./08-equals-and-hash-code.md#53-hashcode-đúng-luật-nhưng-tệ), thêm 20.000 phần tử có mã tốt mà `equals` không được gọi lần nào.

### 3.3. Va chạm: danh sách nối, rồi thành cây

Hai phần tử khác nhau vào cùng ngăn thì chúng **nối thành một danh sách liên kết**, chính là [các nút ở bài 4](./04-linked-list.md#81-ba-loại-danh-sách-liên-kết):

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    static int bucket(Object o, int n) {
        int h = o.hashCode();
        return (h ^ (h >>> 16)) & (n - 1);
    }

    public static void main(String[] args) {
        Set<Integer> set = new HashSet<>();
        for (int x : new int[]{1, 17, 33, 2}) {
            System.out.println(x + " -> bucket " + bucket(x, 16));
            set.add(x);
        }
        System.out.println(set);
    }
}
```

**Kết quả:**

```text
1 -> bucket 1
17 -> bucket 1
33 -> bucket 1
2 -> bucket 2
[1, 17, 33, 2]
```

![Ngăn 1 chứa 1, 17, 33 nối nhau. Khi một ngăn có quá 8 phần tử thì danh sách đổi thành cây](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/10-collision.png)

1, 17, 33 cách nhau đúng 16 nên cùng rơi vào ngăn 1. Tìm `33` phải đi qua 3 nút.

Nếu một ngăn quá đông thì sao? Từ Java 8, khi một ngăn vượt **8 phần tử** (và bảng đã có ít nhất 64 ngăn), danh sách được đổi thành **cây đỏ đen**, tìm trong ngăn đó còn `O(log n)` thay vì `O(n)`. Với `hashCode` viết tử tế, chuyện này gần như không bao giờ xảy ra.

---

## 4. HashSet lớn lên thế nào?

### 4.1. Load factor

Bảng 16 ngăn mà chứa 1.000 phần tử thì mỗi ngăn có khoảng 60, tìm lại chậm như `ArrayList`. Vì vậy `HashSet` đặt ra một ngưỡng:

```text
ngưỡng = số ngăn x load factor = 16 x 0,75 = 12
```

Vượt quá 12 phần tử thì bảng tăng **gấp đôi**. Đo thật trên JDK 21, số ngăn thay đổi như sau:

| Khi thêm phần tử thứ | 1 | 13 | 25 | 49 | 97 | 193 | 385 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Số ngăn thành | 16 | 32 | 64 | 128 | 256 | 512 | 1.024 |

![Bảng 16 ngăn chứa tối đa 12 phần tử, phần tử thứ 13 làm bảng tăng lên 32 ngăn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/10-load-factor.png)

`new HashSet<>()` ban đầu chưa có bảng nào, bảng 16 ngăn chỉ được tạo khi thêm phần tử đầu tiên, giống cách `ArrayList` làm.

**Vì sao là 0,75?** Thấp hơn thì ít va chạm nhưng phí nhiều ngăn trống. Cao hơn thì tiết kiệm chỗ nhưng tìm chậm. 0,75 là điểm cân bằng tốt trong thực tế, và hầu như không ai cần đổi.

### 4.2. Chia lại ngăn

Số ngăn đổi thì công thức `h & (n - 1)` cho kết quả khác, nên mọi phần tử phải được **xếp lại**:

![Từ 16 lên 32 ngăn: 1 và 33 ở lại ngăn 1, 17 chuyển sang ngăn 17](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/10-rehash.png)

Nhờ số ngăn luôn là lũy thừa của 2, việc này rất gọn: mỗi phần tử hoặc **ở lại ngăn cũ**, hoặc chuyển sang ngăn **cũ + 16**. Không bao giờ có khả năng thứ ba.

Một lần chia lại là `O(n)`, nhưng vì mỗi lần đều gấp đôi, tính trung bình mỗi `add` vẫn là `O(1)`, cùng lý lẽ với [ArrayList](./03-array-list.md#43-vì-sao-không-tăng-từng-ô-một).

### 4.3. Đặt trước sức chứa

Biết trước sẽ có khoảng 1.000 phần tử thì viết sao cho khỏi phải chia lại nhiều lần?

| Viết | Số ngăn thật | Có phải chia lại khi đủ 1.000 phần tử |
| :--- | :---: | :---: |
| `new HashSet<>()` | 16, lớn dần | Có, 7 lần |
| `new HashSet<>(1000)` | 1.024 | **Có, 1 lần**, vì ngưỡng chỉ là 768 |
| `HashSet.newHashSet(1000)` | 2.048 | Không |

Cái bẫy nằm ở dòng giữa: số truyền vào constructor là **số ngăn**, không phải số phần tử. Java 19 thêm `newHashSet` để bạn nói thẳng số phần tử dự kiến. Với Java cũ hơn thì tính tay: `new HashSet<>((int) (n / 0.75) + 1)`.

Chỉ nên quan tâm khi có hàng chục nghìn phần tử trở lên.

---

## 5. Chuyện thứ tự

### 5.1. Trông có vẻ ngay ngắn

```java
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<Integer> small = new HashSet<>(List.of(5, 3, 1, 4, 2));
        System.out.println(small);

        Set<Integer> big = new HashSet<>(List.of(50, 3, 100, 4, 20));
        System.out.println(big);
    }
}
```

**Kết quả:**

```text
[1, 2, 3, 4, 5]
[50, 3, 100, 4, 20]
```

Dòng đầu trông như đã sắp xếp. Đó là **ảo giác**: `hashCode` của `Integer` là chính nó, nên số 1 vào ngăn 1, số 2 vào ngăn 2, và duyệt theo ngăn thì ra đúng thứ tự. Gặp số lớn hơn số ngăn thì ảo giác vỡ ngay, như dòng thứ hai.

### 5.2. Thứ tự có thể tự thay đổi

```java
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<Integer> set = new HashSet<>(List.of(100, 20, 5));
        System.out.println("before: " + set);

        for (int i = 1000; i < 1100; i++) {       // thêm 100 số
            set.add(i);
        }
        set.removeIf(x -> x >= 1000);             // rồi xóa đúng 100 số đó
        System.out.println("after:  " + set);
    }
}
```

**Kết quả:**

```text
before: [100, 20, 5]
after:  [5, 20, 100]
```

![Cùng ba số 100, 20, 5 nhưng bảng nhiều ngăn hơn thì chúng nằm ở chỗ khác](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/10-order-changes.png)

Cùng ba phần tử, thứ tự lại khác, chỉ vì bảng đã lớn lên giữa chừng. Nếu bài kiểm tra tự động của bạn so chuỗi in ra từ `HashSet`, nó có thể đang đúng hôm nay và sai vào ngày mai.

> [!IMPORTANT]
> Cần thứ tự thì đừng dùng `HashSet`. Giữ thứ tự thêm: [`LinkedHashSet`](./11-linked-hash-set.md). Sắp xếp: [`TreeSet`](./12-tree-set.md), hoặc chép sang `List` rồi `sort`.

---

## 6. Tự viết một HashSet thu nhỏ

```java
class MyHashSet<E> {
    private static class Node<E> {
        final E item;
        final int hash;                              // nhớ sẵn, khỏi tính lại khi chia ngăn
        Node<E> next;

        Node(E item, int hash, Node<E> next) {
            this.item = item;
            this.hash = hash;
            this.next = next;
        }
    }

    private Node<E>[] table = newTable(4);           // để nhỏ cho dễ thấy lúc lớn lên
    private int size = 0;

    @SuppressWarnings("unchecked")
    private static <E> Node<E>[] newTable(int n) {
        return (Node<E>[]) new Node[n];
    }

    private static int hash(Object o) {
        int h = o == null ? 0 : o.hashCode();        // null luôn vào ngăn 0
        return h ^ (h >>> 16);
    }

    boolean contains(Object o) {
        int h = hash(o);
        for (Node<E> n = table[h & (table.length - 1)]; n != null; n = n.next) {
            if (n.hash == h && java.util.Objects.equals(n.item, o)) {
                return true;
            }
        }
        return false;
    }

    boolean add(E item) {
        if (contains(item)) {
            return false;
        }
        int h = hash(item);
        int i = h & (table.length - 1);
        table[i] = new Node<>(item, h, table[i]);    // nối vào đầu ngăn
        if (++size > table.length * 0.75) {
            resize();
        }
        return true;
    }

    boolean remove(Object o) {
        int h = hash(o);
        int i = h & (table.length - 1);
        Node<E> prev = null;
        for (Node<E> n = table[i]; n != null; prev = n, n = n.next) {
            if (n.hash == h && java.util.Objects.equals(n.item, o)) {
                if (prev == null) {
                    table[i] = n.next;
                } else {
                    prev.next = n.next;
                }
                size--;
                return true;
            }
        }
        return false;
    }

    private void resize() {
        Node<E>[] bigger = newTable(table.length * 2);
        for (Node<E> head : table) {
            for (Node<E> n = head; n != null; n = n.next) {
                int i = n.hash & (bigger.length - 1);
                bigger[i] = new Node<>(n.item, n.hash, bigger[i]);
            }
        }
        System.out.println("  resize " + table.length + " -> " + bigger.length);
        table = bigger;
    }

    void print() {
        for (int i = 0; i < table.length; i++) {
            StringBuilder sb = new StringBuilder("  bucket " + i + ":");
            for (Node<E> n = table[i]; n != null; n = n.next) {
                sb.append(" ").append(n.item);
            }
            System.out.println(sb);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        MyHashSet<Integer> set = new MyHashSet<>();
        for (int x : new int[]{1, 5, 9}) {
            set.add(x);
        }
        set.print();
        System.out.println("add 4");
        set.add(4);
        set.print();
        System.out.println(set.add(5) + " " + set.contains(9) + " " + set.remove(1) + " " + set.contains(1));
    }
}
```

**Kết quả:**

```text
  bucket 0:
  bucket 1: 9 5 1
  bucket 2:
  bucket 3:
add 4
  resize 4 -> 8
  bucket 0:
  bucket 1: 1 9
  bucket 2:
  bucket 3:
  bucket 4: 4
  bucket 5: 5
  bucket 6:
  bucket 7:
false true true false
```

Ban đầu 1, 5, 9 chen nhau trong ngăn 1. Thêm phần tử thứ tư thì vượt ngưỡng `4 x 0,75 = 3`, bảng thành 8 ngăn, và 5 tách ra ngăn riêng.

**So với bản thật:** `HashMap` nối phần tử mới vào **cuối** ngăn, dời nút có sẵn thay vì tạo nút mới khi chia lại, và biết đổi danh sách dài thành cây. Ý tưởng thì giống hệt.

---

## 7. Tốc độ và bộ nhớ

Đo với 1 triệu số nguyên ngẫu nhiên trên máy của mình:

| Việc | `HashSet` | `TreeSet` |
| :--- | ---: | ---: |
| Thêm 1 triệu phần tử | 270 tới 410 ms | 1.060 tới 1.270 ms |
| Hỏi `contains` 1 triệu lần | 130 tới 260 ms | 870 tới 1.030 ms |

![HashSet nhanh hơn TreeSet khoảng 3 tới 6 lần, nhưng tốn bộ nhớ gấp nhiều lần ArrayList](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/10-speed.png)

Cái giá là **bộ nhớ**. Mỗi phần tử cần một nút riêng, cộng thêm các ngăn trống:

| | Bộ nhớ cho mỗi phần tử (chưa tính đối tượng bên trong) |
| :--- | ---: |
| `ArrayList` | Khoảng 5 byte |
| `HashSet` | Khoảng 41 byte |

Vì vậy, danh sách nhỏ chỉ để duyệt thì `ArrayList` vẫn tốt hơn. `HashSet` xứng đáng khi bạn **hỏi "có không?" nhiều lần**, hoặc cần loại trùng.

---

## 8. Dùng cho đúng

| Quy tắc | Vì sao |
| :--- | :--- |
| Phần tử phải có `equals` và `hashCode` đúng | Nếu không thì không loại được trùng ([bài 8, mục 4.4](./08-equals-and-hash-code.md#44-quên-hashcode-thì-sao)) |
| Phần tử nên bất biến | Sửa rồi thì không tìm lại được ([bài 8, mục 7.1](./08-equals-and-hash-code.md#71-sửa-đối-tượng-sau-khi-bỏ-vào-hashset)) |
| Xóa theo điều kiện bằng `removeIf` | Xóa trong for-each gây `ConcurrentModificationException` |
| Đừng dựa vào thứ tự | Có thể đổi khi bảng lớn lên |

```java
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<String> set = new HashSet<>(List.of("a", "bb", "ccc", "dd"));
        set.add(null);                              // cho phép, nhưng chỉ một
        System.out.println(set.add(null) + " " + set.contains(null) + " " + set.size());

        set.remove(null);
        set.removeIf(s -> s.length() == 2);
        System.out.println(set);
    }
}
```

**Kết quả:**

```text
false true 5
[a, ccc]
```

---

## 9. Bài toán

### 9.1. Đoạn dài nhất không lặp ký tự

**Đề:** trong `"abcabcbb"`, đoạn liên tiếp dài nhất không có ký tự lặp là `"abc"`, độ dài 3.

**Ý tưởng: cửa sổ co giãn.** `Set` ghi các ký tự đang nằm trong cửa sổ. Mở rộng bên phải. Gặp ký tự đã có thì thu hẹp bên trái cho tới khi hết trùng.

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    static int longestUnique(String s) {
        Set<Character> window = new HashSet<>();
        int left = 0;
        int best = 0;
        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            while (!window.add(c)) {                 // đã có: bỏ bớt bên trái rồi thử lại
                window.remove(s.charAt(left));
                left++;
            }
            best = Math.max(best, right - left + 1);
        }
        return best;
    }

    public static void main(String[] args) {
        for (String s : new String[]{"abcabcbb", "bbbb", "pwwkew", ""}) {
            System.out.println("\"" + s + "\" -> " + longestUnique(s));
        }
    }
}
```

**Kết quả:**

```text
"abcabcbb" -> 3
"bbbb" -> 1
"pwwkew" -> 3
"" -> 0
```

![Cửa sổ trên chuỗi pwwkew: gặp w thứ hai thì bỏ dần bên trái, đoạn dài nhất là wke](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/10-window.png)

Mỗi ký tự vào cửa sổ một lần và ra nhiều nhất một lần, nên tốc độ là `O(n)`. Bài này nằm trong nhóm được hỏi nhiều nhất ở vòng thuật toán.

### 9.2. Số hạnh phúc

**Đề:** lấy tổng bình phương các chữ số, lặp lại. Nếu tới được 1 thì là số hạnh phúc. Ví dụ 19: 1 + 81 = 82, 64 + 4 = 68, 36 + 64 = 100, rồi 1.

**Ý tưởng:** không tới được 1 thì sẽ **quay vòng mãi**. Ghi lại các số đã đi qua, gặp lại số cũ nghĩa là đang đi vòng.

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    static boolean isHappy(int n) {
        Set<Integer> seen = new HashSet<>();
        while (n != 1) {
            if (!seen.add(n)) {
                return false;                        // gặp lại số cũ: đi vòng
            }
            int sum = 0;
            for (; n > 0; n /= 10) {
                sum += (n % 10) * (n % 10);
            }
            n = sum;
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println("19 " + isHappy(19) + ", 4 " + isHappy(4));
    }
}
```

**Kết quả:**

```text
19 true, 4 false
```

Cùng ý với phát hiện vòng ở [bài LinkedList](./04-linked-list.md#84-phát-hiện-vòng): rùa và thỏ không tốn bộ nhớ, còn `Set` thì dễ viết hơn.

---

## 10. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 10.1. Vì sao số ngăn luôn là lũy thừa của 2?

- `h & (n - 1)` nhanh hơn phép chia và không ra số âm.
- Khi tăng gấp đôi, mỗi phần tử chỉ có hai khả năng: ở lại, hoặc sang ngăn cũ + `n`.

Bù lại, chỉ vài bit cuối của mã băm quyết định số ngăn. Các mã chỉ khác nhau ở **nửa trên** sẽ dồn hết vào một ngăn, nên mới cần bước **trộn bit** `h ^ (h >>> 16)`.

### 10.2. Vì sao cần cây khi đã có danh sách nối?

Để chống trường hợp xấu nhất. Kẻ xấu có thể cố tình gửi lên hàng chục nghìn chuỗi có **cùng mã băm**, biến mọi thao tác thành `O(n)` và làm nghẽn máy chủ. Với cây, trường hợp xấu nhất chỉ còn `O(log n)`, miễn là phần tử so sánh được (`Comparable`, như `String`).

Ngăn chỉ đổi thành cây khi có hơn 8 phần tử **và** bảng có ít nhất 64 ngăn. Bảng còn nhỏ thì `HashMap` chọn cách tăng số ngăn trước. Khi ngăn giảm còn 6 phần tử lúc chia lại, cây được đổi về danh sách.

### 10.3. Trường hợp xấu nhất

| | Trung bình | Xấu nhất |
| :--- | :---: | :---: |
| `add`, `contains`, `remove` | `O(1)` | `O(log n)` khi ngăn là cây, `O(n)` nếu phần tử không so sánh được |

### 10.4. Nhiều luồng

`HashSet` không an toàn. Hai luồng cùng thêm có thể làm mất phần tử. Dùng `ConcurrentHashMap.newKeySet()`, hoặc `Collections.synchronizedSet(...)` khi ít tranh chấp.

---

## 11. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 11.1. Ngăn nào?

```java
import java.util.HashSet;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        System.out.println(new HashSet<>(List.of(16, 1, 32, 2)));
    }
}
```

**Kết quả:**

```text
[16, 32, 1, 2]
```

16 và 32 đều vào ngăn 0, số 1 vào ngăn 1, số 2 vào ngăn 2. Duyệt theo ngăn, trong ngăn 0 thì 16 vào trước đứng trước.

### 11.2. Sức chứa

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<Integer> set = new HashSet<>(100);
        System.out.println(set.size() + " " + set.isEmpty());
    }
}
```

**Kết quả:**

```text
0 true
```

100 là gợi ý số ngăn. Tập hợp vẫn rỗng, giống `new ArrayList<>(100)`.

### 11.3. HashSet chứa chính HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<Set<String>> teams = new HashSet<>();
        Set<String> team = new HashSet<>(Set.of("An"));
        teams.add(team);
        team.add("Binh");                        // sửa phần tử đang nằm trong teams
        System.out.println(teams.contains(team));
        System.out.println(teams.contains(Set.of("An")));
        System.out.println(teams.size());
    }
}
```

**Kết quả:**

```text
false
false
1
```

`hashCode` của `Set` tính từ nội dung, thêm `Binh` là mã đổi. Hỏi bằng nội dung mới thì sai ngăn, hỏi bằng nội dung cũ thì đúng ngăn nhưng `equals` lại không khớp. Phần tử vẫn ở đó mà không ai tìm ra. Hãy dùng `Set.copyOf(team)` khi bỏ vào.

---

## 12. Ví dụ tổng hợp: kiểm tra chính tả

**Yêu cầu:**

- Nạp một từ điển. Kiểm tra từng từ trong câu, không phân biệt hoa thường, bỏ qua dấu câu.
- Từ sai thì gợi ý những từ đúng chỉ khác **một lỗi gõ**: thừa một chữ, thiếu một chữ, sai một chữ, hoặc đảo hai chữ kề nhau.

**Ý tưởng:** đừng so từ sai với cả từ điển. Hãy **tạo ra mọi cách sửa** của nó rồi hỏi từ điển "có từ này không?". Một từ 5 chữ có khoảng 300 cách sửa, tức là 300 câu hỏi, mỗi câu `O(1)`, dù từ điển có một triệu từ.

```java
import java.util.HashSet;
import java.util.List;
import java.util.Set;
import java.util.TreeSet;

class SpellChecker {
    private final Set<String> dictionary;

    SpellChecker(List<String> words) {
        dictionary = new HashSet<>();
        for (String w : words) {
            dictionary.add(w.toLowerCase());
        }
    }

    boolean isCorrect(String word) {
        return dictionary.contains(word.toLowerCase());
    }

    Set<String> suggest(String word) {
        Set<String> result = new TreeSet<>();              // sắp xếp cho dễ đọc
        for (String candidate : oneTypoAway(word.toLowerCase())) {
            if (dictionary.contains(candidate)) {
                result.add(candidate);
            }
        }
        return result;
    }

    private Set<String> oneTypoAway(String w) {
        Set<String> all = new HashSet<>();                 // nhiều cách sửa ra cùng một từ
        for (int i = 0; i <= w.length(); i++) {
            String left = w.substring(0, i);
            String right = w.substring(i);
            if (!right.isEmpty()) {
                all.add(left + right.substring(1));                                      // bỏ một chữ
            }
            if (right.length() > 1) {
                all.add(left + right.charAt(1) + right.charAt(0) + right.substring(2));  // đảo hai chữ
            }
            for (char c = 'a'; c <= 'z'; c++) {
                all.add(left + c + right);                                               // thêm một chữ
                if (!right.isEmpty()) {
                    all.add(left + c + right.substring(1));                              // thay một chữ
                }
            }
        }
        return all;
    }

    void check(String sentence) {
        for (String word : sentence.split("[^a-zA-Z]+")) {
            if (!word.isEmpty() && !isCorrect(word)) {
                System.out.println(word + " -> " + suggest(word));
            }
        }
    }
}

public class Main {
    public static void main(String[] args) {
        SpellChecker checker = new SpellChecker(List.of(
                "I", "drink", "milk", "mill", "tea", "team", "every", "morning", "with", "bread"));
        checker.check("I drnik mlk, taem and tee every morning with braed!");
    }
}
```

**Kết quả:**

```text
drnik -> [drink]
mlk -> [milk]
taem -> [team]
and -> []
tee -> [tea]
braed -> [bread]
```

**Nhìn lại:**

- `and` bị báo sai vì từ điển mẫu không có nó, và không có gợi ý nào. Chương trình chỉ giỏi bằng từ điển của nó.
- Dùng ba `Set` với ba vai trò: `dictionary` để **hỏi nhanh**, `all` để **bỏ trùng** các cách sửa, `result` là `TreeSet` để **sắp xếp** khi hiển thị.
- Đảo ngược câu hỏi là mẹo đáng nhớ: thay vì "từ nào trong từ điển giống từ này?", hãy hỏi "những biến thể này có trong từ điển không?".

**Tự thử thêm:** nạp từ điển từ file, và ưu tiên gợi ý những từ hay dùng hơn (gợi ý: cần `Map` từ sang số lần xuất hiện).

---

## 13. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên `hashCode` hoặc `equals` | Phần tử trùng vẫn lọt vào |
| 2 | Thấy số in ra tăng dần rồi tin `HashSet` có sắp xếp | Chỉ đúng với số nhỏ. Dùng `TreeSet` |
| 3 | Viết test so chuỗi in ra từ `HashSet` | Lúc đúng lúc sai. So bằng `equals` giữa hai `Set` |
| 4 | Sửa phần tử đang nằm trong tập hợp | Không tìm, không xóa được |
| 5 | Tưởng `new HashSet<>(1000)` chứa 1.000 phần tử không phải chia lại | Ngưỡng chỉ 768. Dùng `HashSet.newHashSet(1000)` |
| 6 | Bỏ mảng vào `HashSet` | So theo địa chỉ. Dùng `List` |
| 7 | Dùng `HashSet` cho danh sách chỉ để duyệt | Tốn bộ nhớ gấp khoảng 8 lần `ArrayList` |
| 8 | Dùng chung giữa nhiều luồng | Mất phần tử. Dùng `ConcurrentHashMap.newKeySet()` |
| 9 | Đổi load factor khi chưa đo gì | Hiếm khi có lợi. Để mặc định |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - `HashSet` là một **`HashMap`** mà phần tử là khóa, giá trị là một đối tượng giả.
> - Tìm ngăn: `hashCode`, trộn bit `h ^ (h >>> 16)`, rồi `h & (n - 1)`.
> - Trong ngăn: so mã băm trước, rồi mới gọi `equals`.
> - Va chạm thì nối thành danh sách. Hơn 8 phần tử một ngăn thì thành cây.
> - Bảng bắt đầu với 16 ngăn, vượt **75%** thì **gấp đôi** và chia lại.
> - Thứ tự là thứ tự các ngăn, **có thể đổi** khi bảng lớn lên.
> - `add`, `contains`, `remove` trung bình `O(1)`, đổi lại tốn khoảng 41 byte mỗi phần tử.
> - Biết trước số phần tử: `HashSet.newHashSet(n)`.

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 15.1. Dễ: Tính ngăn bằng tay

Bảng có 16 ngăn. Mã băm của `Integer` là chính số đó, và với số nhỏ thì bước trộn bit không làm thay đổi gì. Các số 5, 21, 16, 37 vào ngăn nào? Những số nào va chạm? Viết chương trình kiểm tra lại.

**Kết quả cần in ra:**

```text
5 -> 5 (32 buckets: 5)
21 -> 5 (32 buckets: 21)
16 -> 0 (32 buckets: 16)
37 -> 5 (32 buckets: 5)
```

<details>
<summary><b>Gợi ý</b></summary>

Số ngăn là `hash & 15`, với số không âm thì giống hệt `hash % 16`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class Main {
    static int bucket(Object key, int buckets) {
        int h = key.hashCode();
        h = h ^ (h >>> 16);
        return h & (buckets - 1);
    }

    public static void main(String[] args) {
        for (int x : new int[] {5, 21, 16, 37}) {
            System.out.println(x + " -> " + bucket(x, 16) + " (32 buckets: " + bucket(x, 32) + ")");
        }
    }
}
```

5, 21 và 37 cùng vào ngăn 5. Khi bảng lớn lên 32 ngăn, số 21 tách ra ngăn 21, đúng bằng ngăn cũ cộng 16. Còn 5 và 37 vẫn ở lại ngăn 5. Đó là lý do lớn lên giúp giảm va chạm.

</details>

### 15.2. Vừa: Hai mảng có phần tử chung không?

Viết `common(int[] a, int[] b)` trả về các số có mặt ở **cả hai** mảng, mỗi số một lần, theo thứ tự xuất hiện trong `b`. Tốc độ phải là `O(n + m)`.

**Kết quả cần in ra** cho `{4, 9, 5, 9}` và `{9, 4, 9, 8, 4}`:

```text
[9, 4]
```

<details>
<summary><b>Gợi ý</b></summary>

Bỏ mảng `a` vào `HashSet`. Duyệt `b`: số nào **xóa được** khỏi tập hợp thì là số chung. Xóa luôn giúp mỗi số chỉ được tính một lần.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class Main {
    static List<Integer> common(int[] a, int[] b) {
        Set<Integer> left = new HashSet<>();
        for (int x : a) {
            left.add(x);
        }
        List<Integer> result = new ArrayList<>();
        for (int x : b) {
            if (left.remove(x)) {
                result.add(x);
            }
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println(common(new int[] {4, 9, 5, 9}, new int[] {9, 4, 9, 8, 4}));
    }
}
```

So từng cặp bằng hai vòng lặp lồng nhau thì hai mảng 100.000 phần tử cần tới 10 tỉ lần so. Cách này chỉ cần khoảng 200.000 lượt tra.

Vì sao `left.remove(x)` xóa theo **giá trị**, trong khi `List.remove(int)` lại xóa theo vị trí? Vì `Set` không có vị trí, nên chỉ có một bản `remove(Object)`.

</details>

### 15.3. Khó: Robot có đi vòng tròn không?

Robot đứng ở (0, 0), nhận lệnh `U`, `D`, `L`, `R` (lên, xuống, trái, phải). Tìm **ô đầu tiên** robot bước vào lần thứ hai. Không có thì in `null`.

**Kết quả cần in ra** cho `RRULD`, `RULD` và `RRR`:

```text
Cell[x=1, y=0]
Cell[x=0, y=0]
null
```

<details>
<summary><b>Gợi ý</b></summary>

Mỗi ô là một `record Cell(int x, int y)`, dùng được ngay làm phần tử của `HashSet`. Nhớ bỏ ô xuất phát vào trước khi đi.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashSet;
import java.util.Set;

record Cell(int x, int y) {
}

public class Main {
    static Cell firstRevisited(String moves) {
        Cell current = new Cell(0, 0);
        Set<Cell> visited = new HashSet<>();
        visited.add(current);

        for (char move : moves.toCharArray()) {
            current = switch (move) {
                case 'U' -> new Cell(current.x(), current.y() + 1);
                case 'D' -> new Cell(current.x(), current.y() - 1);
                case 'L' -> new Cell(current.x() - 1, current.y());
                case 'R' -> new Cell(current.x() + 1, current.y());
                default -> throw new IllegalArgumentException("Unknown move: " + move);
            };
            if (!visited.add(current)) {
                return current;
            }
        }
        return null;
    }

    public static void main(String[] args) {
        System.out.println(firstRevisited("RRULD"));
        System.out.println(firstRevisited("RULD"));
        System.out.println(firstRevisited("RRR"));
    }
}
```

Dùng lớp thường thay cho `record` mà quên `equals` và `hashCode` thì robot không bao giờ nhận ra ô cũ, và cả ba dòng đều in `null`.

</details>

---

## 16. Câu hỏi ôn tập

### Cơ bản

<details>
<summary><b>Câu 1:</b> <code>HashSet</code> có đặc điểm gì?</summary>

Không trùng, không hứa thứ tự, cho một `null`, và `add`, `contains`, `remove` trung bình `O(1)`.

</details>

<details>
<summary><b>Câu 2:</b> Bên trong <code>HashSet</code> dùng gì?</summary>

Một `HashMap`. Phần tử là khóa, giá trị là một đối tượng giả dùng chung tên `PRESENT`.

</details>

<details>
<summary><b>Câu 3:</b> Dựa vào đó, vì sao <code>HashSet</code> không có phần tử trùng?</summary>

Vì khóa của `HashMap` không được trùng. Mỗi phần tử của `HashSet` chính là một khóa. Giá trị đi kèm chỉ là một đối tượng giả dùng chung.

</details>

<details>
<summary><b>Câu 4:</b> <code>HashSet</code> có chứa <code>null</code> được không? Nằm ở ngăn nào?</summary>

Được một. Mã băm của `null` được quy ước là 0, nên nằm ở ngăn 0.

</details>

<details>
<summary><b>Câu 5:</b> Phần tử của <code>HashSet</code> cần có những phương thức nào viết đúng?</summary>

`equals` và `hashCode`. Quên thì hai đối tượng giống hệt nhau vẫn được coi là khác, và `contains` luôn trả lời không có.

</details>

### Các ngăn

<details>
<summary><b>Câu 6:</b> Mô tả các bước tìm số ngăn của một phần tử.</summary>

Lấy `hashCode()`, trộn bit bằng `h ^ (h >>> 16)`, rồi tính `h & (n - 1)` với `n` là số ngăn.

</details>

<details>
<summary><b>Câu 7:</b> Bảng 16 ngăn. Số 35 nằm ở ngăn nào?</summary>

Ngăn 3, vì 35 chia 16 dư 3. Với số không âm và bảng có số ngăn là lũy thừa của 2, `h & 15` cho đúng kết quả của phép chia lấy dư cho 16.

</details>

<details>
<summary><b>Câu 8:</b> Số nào cùng ngăn với số 5 trong bảng 16 ngăn: 20, 21 hay 26?</summary>

21, vì 21 chia 16 dư 5. Còn 20 chia 16 dư 4, 26 dư 10. Khi bảng tăng lên 32 ngăn thì 5 ở ngăn 5, 21 ở ngăn 21, không còn chung nữa.

</details>

<details>
<summary><b>Câu 9:</b> Va chạm là gì, <code>HashSet</code> xử lý ra sao?</summary>

Là khi hai phần tử khác nhau vào cùng ngăn. Chúng nối thành danh sách liên kết trong ngăn đó.

</details>

<details>
<summary><b>Câu 10:</b> Khi nào một ngăn đổi từ danh sách sang cây?</summary>

Khi có hơn 8 phần tử và bảng có ít nhất 64 ngăn. Bảng nhỏ hơn thì tăng số ngăn trước.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao so mã băm trước khi gọi <code>equals</code>?</summary>

Vì so hai số rất nhanh. Mã khác nhau thì chắc chắn không bằng, khỏi phải gọi `equals` tốn thời gian.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao cần bước trộn bit?</summary>

Vì số ngăn chỉ lấy vài bit cuối. Trộn để nửa trên của mã băm cũng góp phần, giảm va chạm.

</details>

### Lớn lên

<details>
<summary><b>Câu 13:</b> Load factor là gì, mặc định bao nhiêu?</summary>

Mức đầy cho phép trước khi tăng bảng. Mặc định 0,75. Bảng đầy 75% là đã tăng gấp đôi, không đợi đầy hẳn. Đây là mức cân bằng giữa tốn bộ nhớ và hay va chạm, hiếm khi cần chỉnh.

</details>

<details>
<summary><b>Câu 14:</b> Bảng 16 ngăn tăng lên 32 khi nào?</summary>

Khi thêm phần tử thứ 13, vì ngưỡng là 16 x 0,75 = 12. Phần tử thứ 12 vẫn vừa ngưỡng nên chưa tăng.

</details>

<details>
<summary><b>Câu 15:</b> Khi bảng tăng gấp đôi, phần tử được xếp lại thế nào?</summary>

Tính lại số ngăn. Mỗi phần tử hoặc ở lại ngăn cũ, hoặc sang ngăn cũ cộng với số ngăn cũ.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao số ngăn luôn là lũy thừa của 2?</summary>

Để dùng `h & (n - 1)` thay cho phép chia, và để việc chia lại chỉ có hai khả năng cho mỗi phần tử.

</details>

<details>
<summary><b>Câu 17:</b> Load factor quá thấp hoặc quá cao thì sao?</summary>

Thấp thì tốn nhiều ngăn trống. Cao thì nhiều va chạm, tìm chậm.

</details>

<details>
<summary><b>Câu 18:</b> <code>new HashSet&lt;&gt;(1000)</code> có chứa 1.000 phần tử mà không phải tăng bảng không?</summary>

Không. Bảng có 1.024 ngăn, ngưỡng 768. Dùng `HashSet.newHashSet(1000)` từ Java 19.

</details>

### Thứ tự

<details>
<summary><b>Câu 19:</b> Vì sao <code>HashSet</code> chứa 3, 1, 2 lại in ra 1, 2, 3?</summary>

Vì `hashCode` của `Integer` là chính nó, nên số nhỏ nằm đúng ngăn mang số đó. Đây là tình cờ, không phải được sắp xếp.

</details>

<details>
<summary><b>Câu 20:</b> Thứ tự của <code>HashSet</code> có thể thay đổi khi nào?</summary>

Khi bảng tăng số ngăn, các phần tử được xếp lại chỗ. Đổi phiên bản Java hoặc đổi dữ liệu cũng có thể làm thứ tự khác đi. Đừng viết code dựa vào nó.

</details>

<details>
<summary><b>Câu 21:</b> Viết test cho phương thức trả về <code>HashSet</code> thì so thế nào?</summary>

So bằng `equals` với một `Set` mong đợi, không so chuỗi in ra.

</details>

### Tốc độ

<details>
<summary><b>Câu 22:</b> Tốc độ xấu nhất của <code>contains</code> là gì?</summary>

`O(log n)` khi ngăn đã thành cây và phần tử so sánh được, `O(n)` nếu không.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao Java 8 thêm cây vào <code>HashMap</code>?</summary>

Để tránh trường hợp nhiều phần tử cùng mã băm làm chậm thành `O(n)`, kể cả khi bị cố ý tấn công.

</details>

<details>
<summary><b>Câu 24:</b> <code>HashSet</code> nhanh hơn <code>ArrayList</code> khi tìm. Cái giá là gì?</summary>

Bộ nhớ: khoảng 41 byte mỗi phần tử so với khoảng 5 byte, và mất thứ tự.

</details>

<details>
<summary><b>Câu 25:</b> Khi nào <code>HashSet</code> không phải lựa chọn tốt?</summary>

Khi cần thứ tự, khi trùng có ý nghĩa, hoặc danh sách nhỏ chỉ để duyệt.

</details>

### Bài toán

<details>
<summary><b>Câu 26:</b> Đoạn con dài nhất không lặp ký tự: <code>Set</code> giữ gì?</summary>

Các ký tự đang nằm trong cửa sổ. Gặp ký tự đã có thì bỏ dần ký tự ở bên trái cho tới khi hết trùng.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao bài trên là <code>O(n)</code> dù có vòng <code>while</code> bên trong?</summary>

Vì mỗi ký tự được thêm một lần và bị bỏ nhiều nhất một lần. Cộng cả bài thì mép trái đi nhiều nhất `n` bước, mép phải cũng `n` bước, tức là không quá `2n`.

</details>

<details>
<summary><b>Câu 28:</b> Phát hiện một quá trình lặp vòng bằng <code>Set</code> thế nào?</summary>

Ghi mọi trạng thái đã qua, `add` trả về `false` nghĩa là gặp lại trạng thái cũ.

</details>

<details>
<summary><b>Câu 29:</b> Kiểm tra chính tả với từ điển một triệu từ, vì sao tạo các biến thể rồi hỏi lại nhanh hơn so với từng từ?</summary>

Vì số biến thể chỉ vài trăm, mỗi lần hỏi là `O(1)`, còn so với từng từ thì phải làm một triệu phép so.

</details>

<details>
<summary><b>Câu 30:</b> Nhiều luồng cùng thêm vào một tập hợp thì dùng gì?</summary>

`ConcurrentHashMap.newKeySet()`. Nó trả về một `Set` bình thường, dùng đủ `add`, `contains`, `remove`. `HashSet` thường thì có thể mất phần tử.

</details>

---

| [« Bài 9: Tập hợp (Set)](./09-set.md) | [Về đầu trang](#bài-10-tập-hợp-băm-hashset) | [Bài 11: Tập hợp giữ thứ tự (LinkedHashSet) »](./11-linked-hash-set.md) |
| :--- | :---: | ---: |
