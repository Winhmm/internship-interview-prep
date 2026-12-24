# Bài 17: Con trỏ duyệt (Iterator)

> **Java Core · Collections · Bài 17/17**
>
> Mười sáu bài qua, bạn đã viết `for (String s : list)` hàng trăm lần, với danh sách, tập hợp, hàng đợi, bảng tra. Bên trong chúng khác nhau hoàn toàn: mảng, nút móc nối, bảng băm, cây. Vậy vì sao **cùng một vòng lặp** lại chạy được với tất cả? Câu trả lời là `Iterator`. Hiểu nó rồi, bạn sẽ biết xóa phần tử trong lúc duyệt sao cho đúng, vì sao `ConcurrentModificationException` xuất hiện dù chỉ có một luồng, và cách làm cho lớp **của chính bạn** dùng được trong for-each.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt `Iterable` và `Iterator`
- [x] Biết for-each được dịch thành cái gì
- [x] Xóa phần tử khi đang duyệt, bằng ba cách đúng
- [x] Giải thích fail-fast, `modCount` và `ConcurrentModificationException`
- [x] Tự viết `Iterator` cho lớp của mình
- [x] Hiểu duyệt "lười": hỏi tới đâu mới làm tới đó
- [x] Nhìn lại toàn bộ 17 bài và chọn đúng collection cho mỗi tình huống

**Bản đồ bài học:**

```mermaid
mindmap
  root((Iterator))
    Hai interface
      Iterable tạo ra con trỏ
      Iterator là con trỏ
    Ba phương thức
      hasNext
      next
      remove
    Xóa khi duyệt
      it.remove
      removeIf
    Fail fast
      modCount
      Một luồng cũng bị
    Tự viết
      Dãy số
      Danh sách liên kết
      Cây
    Duyệt lười
      Dãy vô hạn
      Tải từng trang
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ người **hướng dẫn viên bảo tàng**: chỉ trả lời hai câu, "còn phòng nào không?" và "mời sang phòng tiếp theo". Đó là `hasNext()` và `next()`.
> 2. Khi dạy, viết 5 từ lên bảng và đưa cho một học sinh cây thước để chỉ. Đang chỉ giữa chừng thì bạn xóa một từ rồi hỏi: "giờ em chỉ vào đâu?". Cả lớp sẽ tự hiểu vì sao phải báo lỗi.
> 3. Phải **tự gõ lại** ví dụ ở [mục 5](#5-tự-viết-iterator). Viết được một `Iterator` thì mọi thứ khác trong bài thành hiển nhiên.

> [!NOTE]
> **Kiến thức cần có trước:** [Tổng quan](./01-overview.md), [ArrayList](./03-array-list.md) và [Interface](../oop/08-interface.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Iterator là gì?](#1-iterator-là-gì)
2. [for-each thật ra là gì?](#2-for-each-thật-ra-là-gì)
3. [Xóa trong lúc duyệt](#3-xóa-trong-lúc-duyệt)
4. [Fail-fast: vì sao con trỏ biết mà dừng?](#4-fail-fast-vì-sao-con-trỏ-biết-mà-dừng)
5. [Tự viết Iterator](#5-tự-viết-iterator)
6. [Duyệt lười](#6-duyệt-lười)
7. [Họ hàng của Iterator](#7-họ-hàng-của-iterator)
8. [Tốc độ](#8-tốc-độ)
9. [Bài toán](#9-bài-toán)
10. [Những chi tiết hay bị hỏi](#10-những-chi-tiết-hay-bị-hỏi)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Ví dụ tổng hợp: cửa hàng trực tuyến tải từng trang](#12-ví-dụ-tổng-hợp-cửa-hàng-trực-tuyến-tải-từng-trang)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Nhìn lại cả 17 bài](#15-nhìn-lại-cả-17-bài)
16. [Bài tập thực hành](#16-bài-tập-thực-hành)
17. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn đi tham quan bảo tàng. Bảo tàng này các phòng xếp thành **một dãy dài**. Bảo tàng kia xếp **vòng tròn**. Bảo tàng nọ có cầu thang rẽ nhánh như **cái cây**. Bạn không biết đường, và cũng không cần biết, vì ở đâu cũng có hướng dẫn viên. Bạn chỉ việc hỏi đúng hai câu:

- *"Còn phòng nào nữa không ạ?"*
- *"Cho em sang phòng tiếp theo."*

Mỗi đoàn khách có **hướng dẫn viên riêng**. Đoàn A đang ở phòng 2, đoàn B đang ở phòng 5, không ai ảnh hưởng tới ai.

Rồi giữa buổi, có người dỡ mất một phòng. Hướng dẫn viên nhìn lại sơ đồ, thấy không khớp, và **dừng ngay**: *"Xin lỗi, bảo tàng vừa thay đổi, tôi không dẫn tiếp được."* Nghe khó chịu, nhưng còn hơn là dẫn cả đoàn đi vào tường.

Trong Java, bảo tàng là collection, hướng dẫn viên là `Iterator`, và câu xin lỗi đó là `ConcurrentModificationException`.

![Ba bảo tàng có sơ đồ khác nhau, nhưng khách chỉ cần hỏi hướng dẫn viên đúng hai câu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`Iterable`** | Thứ duyệt được, biết tạo ra con trỏ | Bảo tàng |
| **`Iterator`** | Con trỏ đang đứng ở một chỗ | Hướng dẫn viên |
| **`hasNext()`** | Còn phần tử nào không? | "Còn phòng nào không?" |
| **`next()`** | Đưa phần tử kế tiếp, và bước tới | "Sang phòng tiếp theo" |
| **Fail-fast** | Thấy bất thường thì dừng ngay | Dừng tour khi bảo tàng thay đổi |
| **`modCount`** | Số lần collection đã bị sửa | Số phiên bản của sơ đồ |
| **Bản chụp (snapshot)** | Duyệt trên bản sao lúc bắt đầu | Xem ảnh chụp bảo tàng |
| **Lười (lazy)** | Hỏi tới đâu mới làm tới đó | Quán gọi món mới nấu |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 15 | Hiểu for-each, xóa đúng khi duyệt, nắm lại cả 17 bài |
| **Lần hai** | 4.1, 4.2, 5, 6, 8, 12 | Giải thích được fail-fast, tự viết `Iterator` |
| **Khi ôn phỏng vấn** | 4.3, 7, 9, 10, 11 | Giải bài toán và trả lời câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#16-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Iterator là gì?

### 1.1. Một con trỏ, ba phương thức

```java
import java.util.Iterator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> rooms = List.of("paintings", "coins", "dinosaurs");

        Iterator<String> guide = rooms.iterator();      // xin một hướng dẫn viên
        while (guide.hasNext()) {                       // còn phòng nào không?
            String room = guide.next();                 // sang phòng tiếp theo
            System.out.println(room);
        }
        System.out.println(guide.hasNext());
    }
}
```

**Kết quả:**

```text
paintings
coins
dinosaurs
false
```

![Con trỏ đứng ở khe trước phần tử đầu, mỗi lần next thì nhảy qua một phần tử và trả nó về](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-cursor.png)

Lúc mới tạo, con trỏ đứng **trước** phần tử đầu tiên, chưa chỉ vào ai cả. `next()` làm hai việc cùng lúc: **nhảy qua** một phần tử, và **trả về** phần tử vừa nhảy qua.

| Phương thức | Làm gì | Lưu ý |
| :--- | :--- | :--- |
| `hasNext()` | Hỏi còn phần tử không | Chỉ hỏi, gọi bao nhiêu lần cũng không di chuyển |
| `next()` | Bước tới và trả về phần tử | Hết rồi mà vẫn gọi thì ném `NoSuchElementException` |
| `remove()` | Xóa phần tử **vừa** được `next()` trả về | Mỗi lần `next()` chỉ được xóa một lần |

### 1.2. Iterable và Iterator

Hai tên gần giống nhau, rất dễ lẫn:

| | `Iterable<T>` | `Iterator<T>` |
| :--- | :--- | :--- |
| Nghĩa | "Tôi **duyệt được**" | "Tôi **đang duyệt**, tới chỗ này rồi" |
| Phương thức chính | `iterator()` | `hasNext()`, `next()` |
| Trong câu chuyện | Bảo tàng | Hướng dẫn viên |
| Dùng lại được không | Có, xin bao nhiêu con trỏ cũng được | **Không**, đi hết là hết |
| Dùng trong for-each | Có | Không |

![Iterable tạo ra nhiều Iterator, mỗi Iterator nhớ vị trí riêng của mình](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-iterable-vs-iterator.png)

```java
import java.util.Iterator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> rooms = List.of("paintings", "coins", "dinosaurs");
        Iterator<String> groupA = rooms.iterator();
        Iterator<String> groupB = rooms.iterator();

        groupA.next();
        groupA.next();
        System.out.println("A: " + groupA.next() + ", B: " + groupB.next());
        System.out.println(groupA.hasNext() + " " + groupB.hasNext());
    }
}
```

**Kết quả:**

```text
A: dinosaurs, B: paintings
false true
```

`Collection` kế thừa `Iterable`, nên `List`, `Set`, `Queue` đều duyệt được. `Map` thì không, nhưng ba khung nhìn `keySet()`, `values()`, `entrySet()` của nó thì có.

### 1.3. Một đoạn code cho mọi loại

Đây là lý do `Iterator` ra đời: người dùng không cần biết bên trong chứa dữ liệu kiểu gì.

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.TreeSet;

public class Main {
    static int total(Iterable<Integer> numbers) {       // nhận bất cứ thứ gì duyệt được
        int sum = 0;
        for (int n : numbers) {
            sum += n;
        }
        return sum;
    }

    public static void main(String[] args) {
        List<Integer> data = List.of(5, 1, 4);
        System.out.println(total(new ArrayList<>(data)));                    // mảng
        System.out.println(total(new TreeSet<>(data)));                      // cây
        System.out.println(total(new ArrayDeque<>(data)));                   // mảng vòng
        System.out.println(total(new TreeMap<>(Map.of("a", 5, "b", 5)).values()));
    }
}
```

**Kết quả:**

```text
10
10
10
10
```

`total` chỉ nói chuyện với `Iterable`. Đó là [tính đa hình](../oop/06-polymorphism.md) làm việc: cùng gọi `next()`, `ArrayList` tăng chỉ số, `LinkedList` đi theo mũi tên, `TreeSet` leo tới nút kế vị.

---

## 2. for-each thật ra là gì?

### 2.1. Trình biên dịch viết hộ bạn

Bạn viết:

```java
for (String s : list) {
    System.out.println(s);
}
```

Trình biên dịch dịch thành:

```java
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    System.out.println(s);
}
```

for-each chỉ là cách viết gọn. Bên dưới vẫn là con trỏ ở mục 1.1.

![for-each được dịch thành iterator, hasNext và next](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-for-each.png)

Muốn tận mắt thấy thì viết một lớp biết kể lại mình bị gọi những gì:

```java
import java.util.Iterator;

class Noisy implements Iterable<Integer> {
    @Override
    public Iterator<Integer> iterator() {
        System.out.println("iterator()");
        return new Iterator<>() {
            private int n = 0;

            @Override
            public boolean hasNext() {
                System.out.println("  hasNext() -> " + (n < 2));
                return n < 2;
            }

            @Override
            public Integer next() {
                System.out.println("  next() -> " + (n + 1));
                return ++n;
            }
        };
    }
}

public class Main {
    public static void main(String[] args) {
        for (int x : new Noisy()) {
            System.out.println("    body " + x);
        }
    }
}
```

**Kết quả:**

```text
iterator()
  hasNext() -> true
  next() -> 1
    body 1
  hasNext() -> true
  next() -> 2
    body 2
  hasNext() -> false
```

`iterator()` gọi một lần, `hasNext()` gọi **nhiều hơn** `next()` đúng một lần, vì câu hỏi cuối cùng nhận câu trả lời "không".

> [!NOTE]
> Riêng với **mảng**, for-each được dịch thành vòng lặp có chỉ số bình thường, vì mảng không phải là `Iterable`.

### 2.2. Khi nào vẫn phải tự viết while?

for-each giấu mất con trỏ, nên những việc cần cầm con trỏ thì phải viết tay:

- **Xóa** phần tử trong lúc duyệt ([mục 3](#3-xóa-trong-lúc-duyệt)).
- Đi qua **hai** collection song song.
- Dừng lại giữa chừng rồi **đi tiếp** sau đó.

```java
import java.util.Iterator;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        List<String> names = List.of("An", "Binh", "Chi");
        Set<String> seats = new LinkedHashSet<>(List.of("A1", "A2"));      // Set không có get(i)

        Iterator<String> n = names.iterator();
        Iterator<String> s = seats.iterator();
        while (n.hasNext() && s.hasNext()) {                                // đi song song
            System.out.println(n.next() + " sits at " + s.next());
        }
        while (n.hasNext()) {                                               // đi tiếp phần còn lại
            System.out.println(n.next() + " has no seat");
        }
    }
}
```

**Kết quả:**

```text
An sits at A1
Binh sits at A2
Chi has no seat
```

**Đọc kết quả:** vòng lặp đầu dừng khi **một trong hai** bên hết, ở đây là hết ghế. Con trỏ `n` lúc đó đang đứng trước Chi, nên vòng lặp thứ hai đi tiếp từ Chi chứ không quay lại An. for-each không làm được chuyện "đi tiếp" này, vì mỗi for-each luôn bắt đầu lại từ đầu.

---

## 3. Xóa trong lúc duyệt

### 3.1. Cách sai

```java
import java.util.ArrayList;
import java.util.ConcurrentModificationException;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> scores = new ArrayList<>(List.of(3, 8, 4, 9, 7));
        try {
            for (Integer s : scores) {
                if (s < 5) {
                    scores.remove(s);             // xóa sau lưng con trỏ
                }
            }
        } catch (ConcurrentModificationException e) {
            System.out.println("ConcurrentModificationException, " + scores);
        }
    }
}
```

**Kết quả:**

```text
ConcurrentModificationException, [8, 4, 9, 7]
```

Bạn xóa bằng **danh sách**, còn đi thì bằng **con trỏ**. Con trỏ không được báo tin, nên lần `next()` kế tiếp nó thấy mọi thứ không khớp và dừng lại. Danh sách lúc này đã bị xóa **dở dang**: số 3 mất rồi, số 4 thì chưa.

### 3.2. Cách đúng: nhờ chính con trỏ xóa

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> scores = new ArrayList<>(List.of(3, 8, 4, 9, 7));
        Iterator<Integer> it = scores.iterator();
        while (it.hasNext()) {
            int s = it.next();
            if (s < 5) {
                it.remove();                      // xóa phần tử vừa next() ra
                System.out.println("removed " + s + " -> " + scores);
            }
        }
    }
}
```

**Kết quả:**

```text
removed 3 -> [8, 4, 9, 7]
removed 4 -> [8, 9, 7]
```

![Xóa qua danh sách thì con trỏ không biết, xóa qua con trỏ thì nó tự lùi lại một bước và đi tiếp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-remove.png)

`it.remove()` xóa xong thì con trỏ **tự chỉnh vị trí** và cập nhật sổ của mình, nên đi tiếp bình thường.

Hai điều phải nhớ:

1. Gọi `next()` **trước**, `remove()` sau. Chưa `next()` thì chưa có ai để xóa.
2. Mỗi `next()` chỉ `remove()` được **một lần**. Vi phạm một trong hai thì gặp `IllegalStateException`.

### 3.3. Cách gọn nhất: removeIf

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        List<Integer> scores = new ArrayList<>(List.of(3, 8, 4, 9, 7));
        scores.removeIf(s -> s < 5);
        System.out.println(scores);

        Map<String, Integer> stock = new TreeMap<>(Map.of("tea", 0, "milk", 7, "sugar", 0));
        stock.entrySet().removeIf(e -> e.getValue() == 0);      // Map thì đi qua khung nhìn
        System.out.println(stock);
    }
}
```

**Kết quả:**

```text
[8, 9, 7]
{milk=7}
```

**Đọc code:** `s -> s < 5` là điều kiện xóa, đọc là "xóa mọi `s` nhỏ hơn 5". Hãy cẩn thận chiều của điều kiện: đây là điều kiện để **xóa**, ngược với `filter` của Stream là điều kiện để **giữ**. Với `Map`, `e.getValue() == 0` xóa mọi món đã hết hàng.

### 3.4. Chọn cách nào?

| Tình huống | Dùng |
| :--- | :--- |
| Xóa theo một điều kiện | **`removeIf`**, lựa chọn đầu tiên |
| Xóa, đồng thời làm việc khác với phần tử (ghi log, chuyển chỗ) | `it.remove()` |
| Cần dừng sớm sau khi xóa đủ | `it.remove()` |
| Vừa duyệt vừa **chen thêm** hoặc thay | `ListIterator`, xem [bài 2, mục 6.2](./02-list.md#62-listiterator-đi-tới-đi-lui-sửa-tại-chỗ) |
| Muốn giữ nguyên bản gốc | Tạo danh sách mới bằng `stream().filter(...).toList()` |

Trên `ArrayList` lớn, hai cách đúng chênh nhau rất xa. Xóa một nửa trong 200.000 phần tử, đo trên máy của mình:

| Cách | Thời gian |
| :--- | ---: |
| `ArrayList`, `it.remove()` | 730 tới 780 ms |
| `ArrayList`, `removeIf` | 2 tới 13 ms |
| `LinkedList`, `it.remove()` | 2 tới 9 ms |

![ArrayList với it.remove mất hơn 700 ms, removeIf chỉ vài ms](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-remove-speed.png)

Mỗi lần `it.remove()`, `ArrayList` phải dồn cả đoạn sau lên một ô. `removeIf` thì xem hết một lượt rồi dồn **một lần duy nhất**. `LinkedList` không phải dồn gì cả.

---

## 4. Fail-fast: vì sao con trỏ biết mà dừng?

### 4.1. Hai con số

Collection giữ một biến đếm tên `modCount`: mỗi lần thêm hoặc xóa thì tăng 1. Lúc được tạo ra, con trỏ **chép lại** con số đó vào sổ của mình, gọi là `expectedModCount`. Trước mỗi bước, nó so hai số. Đây là mã nguồn của `ArrayList`, rút gọn:

```java
class Itr implements Iterator<E> {
    int cursor;                              // vị trí sẽ trả về ở lần next() tới
    int lastRet = -1;                        // vị trí vừa trả về, -1 là chưa có
    int expectedModCount = modCount;         // chép lại lúc được tạo

    public boolean hasNext() {
        return cursor != size;               // lưu ý: ở đây KHÔNG so modCount
    }

    public E next() {
        if (modCount != expectedModCount) {
            throw new ConcurrentModificationException();
        }
        lastRet = cursor;
        cursor++;
        return elementData[lastRet];
    }

    public void remove() {
        if (lastRet < 0) {
            throw new IllegalStateException();       // chưa next(), hoặc đã xóa rồi
        }
        ArrayList.this.remove(lastRet);
        cursor = lastRet;                            // lùi lại một bước
        lastRet = -1;
        expectedModCount = modCount;                 // chép lại số mới
    }
}
```

![Con trỏ chép modCount lúc tạo, danh sách bị sửa thì hai số lệch nhau, next phát hiện và dừng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-modcount.png)

Đọc kỹ `remove()` sẽ hiểu mọi quy tắc ở mục 3.2. Xóa xong thì `cursor` lùi lại, `expectedModCount` được cập nhật, còn `lastRet` về `-1` nên không xóa được lần hai.

> [!IMPORTANT]
> Chữ *Concurrent* trong `ConcurrentModificationException` làm nhiều người tưởng phải có nhiều luồng. Không phải. **Một luồng** vừa duyệt vừa sửa là đủ. "Concurrent" ở đây nghĩa là "sửa trong khi đang duyệt".

### 4.2. Có khi nó không phát hiện ra

Nhìn lại `hasNext()`: nó không so `modCount`. Vì vậy có một trường hợp lọt lưới, đã gặp ở [bài 1, mục 13.1](./01-overview.md#131-xóa-mà-không-bị-báo-lỗi):

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("An", "Binh", "Chi"));
        for (String s : names) {
            System.out.println("visit " + s);
            if (s.equals("Binh")) {
                names.remove(s);                 // xóa phần tử áp chót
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
[An, Chi]
```

Sau khi xóa `Binh`, danh sách còn 2 phần tử, mà con trỏ cũng đang ở vị trí 2. `hasNext()` thấy `2 != 2` là sai nên trả lời "hết rồi", vòng lặp kết thúc êm đẹp, và `Chi` **không bao giờ được ghé thăm**.

Bài học: fail-fast giúp bạn **tìm lỗi**, không phải để dựa vào. Đừng bao giờ bắt `ConcurrentModificationException` rồi chạy tiếp như không có gì.

### 4.3. Những collection không báo lỗi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Các collection dành cho nhiều luồng chọn cách khác:

```java
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArrayList;

public class Main {
    public static void main(String[] args) {
        List<String> guests = new CopyOnWriteArrayList<>(List.of("An", "Binh"));
        for (String g : guests) {
            guests.add(g + "'s friend");              // sửa thoải mái khi đang duyệt
            System.out.println("visit " + g);
        }
        System.out.println(guests);

        Map<String, Integer> stock = new ConcurrentHashMap<>(Map.of("tea", 0, "milk", 7));
        for (String k : stock.keySet()) {
            if (stock.get(k) == 0) {
                stock.remove(k);                      // không ném lỗi
            }
        }
        System.out.println(stock);
    }
}
```

**Kết quả:**

```text
visit An
visit Binh
[An, Binh, An's friend, Binh's friend]
{milk=7}
```

![Ba cách ứng xử khi bị sửa giữa chừng: dừng ngay, duyệt bản chụp, hoặc cứ đi tiếp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-three-behaviours.png)

| Cách ứng xử | Lớp | Khi bị sửa giữa chừng |
| :--- | :--- | :--- |
| **Fail-fast** | `ArrayList`, `HashMap`, `HashSet`, `TreeMap`... | Ném lỗi ở bước kế tiếp |
| **Bản chụp** | `CopyOnWriteArrayList` | Vẫn duyệt nội dung lúc bắt đầu, không thấy cái mới |
| **Nhất quán yếu** | `ConcurrentHashMap`, `ConcurrentLinkedQueue` | Đi tiếp, có thể thấy hoặc không thấy thay đổi |

`CopyOnWriteArrayList` trả giá đắt: mỗi lần sửa là **chép lại cả mảng**. Chỉ hợp khi đọc rất nhiều, sửa rất ít, như danh sách người đăng ký nhận thông báo.

---

## 5. Tự viết Iterator

### 5.1. Dãy số

Muốn viết `for (int x : new Range(1, 5))` giống Python thì chỉ cần cài đặt `Iterable`:

```java
import java.util.Iterator;
import java.util.NoSuchElementException;

class Range implements Iterable<Integer> {
    private final int from;
    private final int to;

    Range(int from, int to) {
        this.from = from;
        this.to = to;
    }

    @Override
    public Iterator<Integer> iterator() {
        return new Iterator<>() {
            private int next = from;                 // vị trí nằm trong con trỏ, không nằm trong Range

            @Override
            public boolean hasNext() {
                return next <= to;                   // chỉ hỏi, không thay đổi gì
            }

            @Override
            public Integer next() {
                if (!hasNext()) {
                    throw new NoSuchElementException();
                }
                return next++;
            }
        };
    }
}

public class Main {
    public static void main(String[] args) {
        Range r = new Range(1, 3);
        for (int a : r) {
            for (int b : r) {                        // lồng nhau vẫn đúng
                System.out.print(a * b + " ");
            }
        }
        System.out.println();
        r.forEach(x -> System.out.print(x + "! "));  // được tặng kèm từ Iterable
        System.out.println();
    }
}
```

**Kết quả:**

```text
1 2 3 2 4 6 3 6 9 
1! 2! 3!
```

![Hai vòng lặp lồng nhau trên cùng một Range, mỗi vòng có con trỏ riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-range.png)

**Ba quy tắc khi tự viết:**

1. `hasNext()` **không được** làm thay đổi vị trí. Người ta có quyền gọi nó mười lần liên tiếp.
2. `next()` khi hết phải ném `NoSuchElementException`, đừng trả về `null`.
3. `iterator()` phải trả về một con trỏ **mới** mỗi lần được gọi. Để biến vị trí trong lớp chính là vòng lặp lồng nhau hỏng ngay.

### 5.2. Danh sách liên kết của bạn

[Bài 4](./04-linked-list.md) đã cho bạn các nút móc nối. Thêm `Iterable` là nó sánh vai được với collection của Java. Bản này có cả `remove()`:

```java
import java.util.Iterator;
import java.util.NoSuchElementException;

class Playlist implements Iterable<String> {
    private static class Node {
        final String song;
        Node next;

        Node(String song) {
            this.song = song;
        }
    }

    private Node head;
    private Node tail;

    Playlist add(String song) {
        Node n = new Node(song);
        if (head == null) {
            head = n;
        } else {
            tail.next = n;
        }
        tail = n;
        return this;                                  // để gọi nối tiếp
    }

    @Override
    public Iterator<String> iterator() {
        return new Iterator<>() {
            private Node upcoming = head;             // sẽ trả về ở lần next() tới
            private Node current;                     // vừa trả về
            private Node before;                      // đứng trước current, cần để xóa

            @Override
            public boolean hasNext() {
                return upcoming != null;
            }

            @Override
            public String next() {
                if (upcoming == null) {
                    throw new NoSuchElementException();
                }
                if (current != null) {
                    before = current;                 // bước tới, trừ khi current vừa bị xóa
                }
                current = upcoming;
                upcoming = upcoming.next;
                return current.song;
            }

            @Override
            public void remove() {
                if (current == null) {
                    throw new IllegalStateException();
                }
                if (before == null) {
                    head = current.next;              // xóa nút đầu
                } else {
                    before.next = current.next;       // bắc cầu qua nút bị xóa
                }
                if (current == tail) {
                    tail = before;
                }
                current = null;                       // không cho xóa lần hai
            }
        };
    }
}

public class Main {
    public static void main(String[] args) {
        Playlist p = new Playlist().add("Rain").add("Ad 1").add("Ad 2").add("Sun").add("Ad 3");
        for (Iterator<String> it = p.iterator(); it.hasNext(); ) {
            if (it.next().startsWith("Ad")) {
                it.remove();
            }
        }
        p.add("Moon");                                // tail phải còn đúng sau khi xóa cuối
        for (String s : p) {
            System.out.print(s + " ");
        }
        System.out.println();
    }
}
```

**Kết quả:**

```text
Rain Sun Moon
```

Hai quảng cáo đứng **liền nhau** và một quảng cáo ở **cuối** là hai trường hợp dễ sai nhất. Ví dụ cố tình đặt cả hai vào để thử.

---

## 6. Duyệt lười

### 6.1. Dãy không bao giờ hết

`Iterator` không bắt buộc phải có sẵn dữ liệu. Nó có thể **tính ra** phần tử kế tiếp đúng lúc bạn hỏi. Vì vậy một dãy **vô hạn** vẫn viết được, miễn là bạn biết dừng:

```java
import java.util.Iterator;

public class Main {
    static Iterable<Long> fibonacci() {
        return () -> new Iterator<>() {               // Iterable chỉ có một phương thức trừu tượng
            private long a = 0;
            private long b = 1;

            @Override
            public boolean hasNext() {
                return true;                          // lúc nào cũng còn
            }

            @Override
            public Long next() {
                long result = a;
                a = b;
                b = result + b;
                return result;
            }
        };
    }

    public static void main(String[] args) {
        for (long f : fibonacci()) {
            if (f > 100) {
                break;                                // người dùng quyết định lúc dừng
            }
            System.out.print(f + " ");
        }
        System.out.println();
    }
}
```

**Kết quả:**

```text
0 1 1 2 3 5 8 13 21 34 55 89
```

Cất dãy này vào `List` thì không bao giờ cất xong. Con trỏ thì chỉ cần nhớ **hai con số**.

### 6.2. Nhìn trước một bước

Viết con trỏ chỉ trả về những phần tử **thỏa điều kiện** thì gặp chuyện khó: làm sao `hasNext()` biết còn hay hết, khi chưa đi tìm? Cách giải là **tìm sẵn một phần tử để dành**:

```java
import java.util.Iterator;
import java.util.List;
import java.util.NoSuchElementException;
import java.util.function.Predicate;

class Filtered<T> implements Iterator<T> {
    private final Iterator<T> source;
    private final Predicate<T> rule;
    private T ready;                                 // phần tử để dành
    private boolean hasReady;

    Filtered(Iterator<T> source, Predicate<T> rule) {
        this.source = source;
        this.rule = rule;
        findNext();
    }

    private void findNext() {
        hasReady = false;
        while (source.hasNext()) {
            T candidate = source.next();
            if (rule.test(candidate)) {
                ready = candidate;
                hasReady = true;
                return;
            }
        }
    }

    @Override
    public boolean hasNext() {
        return hasReady;
    }

    @Override
    public T next() {
        if (!hasReady) {
            throw new NoSuchElementException();
        }
        T result = ready;
        findNext();                                  // đưa cái này, tìm sẵn cái sau
        return result;
    }
}

public class Main {
    public static void main(String[] args) {
        Iterator<Integer> even = new Filtered<>(List.of(1, 4, 7, 6, 9).iterator(), x -> x % 2 == 0);
        while (even.hasNext()) {
            System.out.print(even.next() + " ");
        }
        System.out.println();
    }
}
```

**Kết quả:**

```text
4 6
```

![Con trỏ lọc luôn để dành sẵn một phần tử, đưa nó ra rồi đi tìm phần tử kế tiếp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-look-ahead.png)

Mẫu "để dành một phần tử" này là chìa khóa của rất nhiều bài phỏng vấn về `Iterator`, trong đó có [mục 9.1](#91-nhìn-trước-mà-không-lấy).

`Stream` của Java 8 cũng lười theo đúng tinh thần đó: `filter`, `map` không chạy gì cả cho tới khi có người hỏi kết quả.

---

## 7. Họ hàng của Iterator

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| | Đi lui | Xóa | Thêm, thay | Dùng cho |
| :--- | :---: | :---: | :---: | :--- |
| **`Iterator`** | Không | Có | Không | Mọi `Collection` |
| **`ListIterator`** | Có | Có | Có | Chỉ `List` |
| **`Enumeration`** | Không | Không | Không | Lớp cũ như `Vector`, đã lỗi thời |
| **`Spliterator`** | Không | Không | Không | Chia nhỏ để `Stream` chạy song song |

`ListIterator` đã học kỹ ở [bài 2, mục 6.2](./02-list.md#62-listiterator-đi-tới-đi-lui-sửa-tại-chỗ). `Spliterator` thì chỉ cần biết nó tồn tại: tên ghép từ *split* và *iterator*, biết tự **chẻ đôi** công việc cho nhiều luồng.

---

## 8. Tốc độ

Tính tổng một danh sách, đo trên máy của mình (mili giây):

| | for-each | `get(i)` |
| :--- | ---: | ---: |
| `ArrayList`, 1 triệu phần tử | 3 tới 15 | 2 tới 11 |
| `LinkedList`, **20 nghìn** phần tử | Khoảng 1 | **126 tới 165** |

![for-each nhanh với cả hai loại danh sách, get(i) trên LinkedList chậm hơn hàng trăm lần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-speed.png)

Với `ArrayList` hai cách gần như nhau. Với `LinkedList`, `get(i)` phải đi lại từ đầu mỗi lần, còn con trỏ thì **đứng sẵn** ở nút hiện tại nên chỉ việc bước tới.

Kết luận dễ nhớ: **mặc định dùng for-each**. Nó nhanh với mọi loại collection, ngắn gọn, và không bao giờ sai chỉ số. Chỉ dùng `i` khi bạn thật sự cần con số `i`.

---

## 9. Bài toán

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 9.1. Nhìn trước mà không lấy

**Đề (Peeking Iterator):** bọc một `Iterator` có sẵn, thêm phương thức `peek()` để xem phần tử kế tiếp mà **không** bước qua nó.

Thử ngay công dụng: **trộn hai dãy đã sắp xếp**. Muốn biết lấy bên nào thì phải nhìn trước cả hai bên.

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

class Peeking<T> implements Iterator<T> {
    private final Iterator<T> source;
    private T ready;
    private boolean hasReady;

    Peeking(Iterator<T> source) {
        this.source = source;
    }

    T peek() {
        if (!hasReady) {
            ready = source.next();                   // lấy ra để dành
            hasReady = true;
        }
        return ready;
    }

    @Override
    public boolean hasNext() {
        return hasReady || source.hasNext();
    }

    @Override
    public T next() {
        T result = peek();
        hasReady = false;                            // đã đưa đi, hết để dành
        return result;
    }
}

public class Main {
    static List<Integer> merge(Iterator<Integer> first, Iterator<Integer> second) {
        Peeking<Integer> a = new Peeking<>(first);
        Peeking<Integer> b = new Peeking<>(second);
        List<Integer> out = new ArrayList<>();
        while (a.hasNext() && b.hasNext()) {
            out.add(a.peek() <= b.peek() ? a.next() : b.next());
        }
        a.forEachRemaining(out::add);                // đổ nốt phần còn lại
        b.forEachRemaining(out::add);
        return out;
    }

    public static void main(String[] args) {
        System.out.println(merge(List.of(1, 5, 9).iterator(), List.of(2, 3, 10, 12).iterator()));
    }
}
```

**Kết quả:**

```text
[1, 2, 3, 5, 9, 10, 12]
```

![Trộn hai dãy: nhìn trước hai đầu, lấy số nhỏ hơn, bên kia vẫn đứng yên](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-merge.png)

Trộn kiểu này không cần nạp hết hai dãy vào bộ nhớ. Hai file đã sắp xếp nặng hàng chục GB vẫn trộn được, vì lúc nào cũng chỉ giữ hai phần tử.

### 9.2. Duyệt cây tăng dần

**Đề (BST Iterator):** viết con trỏ đi qua [cây tìm kiếm](./12-tree-set.md#4-bên-trong-cây-tìm-kiếm) theo thứ tự tăng dần. Không được đổ hết cây ra danh sách.

**Ý tưởng:** phần tử nhỏ nhất nằm tận cùng bên trái. Đi xuống trái và **chồng** các nút đã qua vào [ngăn xếp](./05-stack.md), để lát nữa quay lại. Lấy một nút ra xong thì xử lý nhánh phải của nó cũng y như vậy.

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Iterator;

class Tree implements Iterable<Integer> {
    private record Node(int key, Node left, Node right) { }

    private final Node root = new Node(50,
            new Node(25, new Node(12, null, null), new Node(37, null, null)),
            new Node(75, new Node(62, null, null), null));

    @Override
    public Iterator<Integer> iterator() {
        Deque<Node> waiting = new ArrayDeque<>();
        pushLeft(waiting, root);
        return new Iterator<>() {
            @Override
            public boolean hasNext() {
                return !waiting.isEmpty();
            }

            @Override
            public Integer next() {
                Node n = waiting.pop();              // rỗng thì tự ném NoSuchElementException
                pushLeft(waiting, n.right());
                return n.key();
            }
        };
    }

    private static void pushLeft(Deque<Node> stack, Node n) {
        for (; n != null; n = n.left()) {
            stack.push(n);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        for (int key : new Tree()) {
            System.out.print(key + " ");
        }
        System.out.println();
    }
}
```

**Kết quả:**

```text
12 25 37 50 62 75
```

![Ngăn xếp giữ các nút đang chờ: ban đầu 50, 25, 12, lấy 12 ra rồi tới 25, sau 25 thì đẩy 37 vào](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-tree-iterator.png)

Bộ nhớ chỉ bằng **chiều cao** của cây, không phải số phần tử. Và người gọi lấy ba số đầu rồi dừng cũng được, phần còn lại không ai phải đụng tới.

---

## 10. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 10.1. Iterator là một mẫu thiết kế

*Iterator Pattern* là một trong 23 mẫu thiết kế kinh điển: **tách việc duyệt ra khỏi việc lưu trữ**. Collection lo cất dữ liệu, con trỏ lo nhớ vị trí. Nhờ tách ra nên nhiều người duyệt cùng lúc được, và đổi cách lưu trữ bên trong mà code bên ngoài không phải sửa.

### 10.2. Vì sao Iterator có remove mà không có add?

Với danh sách thì "chen vào đây" có nghĩa. Với `HashSet` hay `TreeSet`, phần tử nằm đâu do mã băm hoặc phép so sánh quyết định, "chen vào đây" là vô nghĩa. `Iterator` phải dùng chung cho tất cả nên chỉ giữ phần ai cũng làm được. Riêng `List` thì có `ListIterator`.

### 10.3. remove là phương thức không bắt buộc

Trong interface `Iterator`, `remove()` là phương thức `default` luôn ném `UnsupportedOperationException`. Vì vậy lớp `Range` ở mục 5.1 không cần viết nó. Con trỏ của `List.of(...)` cũng ném lỗi này, vì danh sách đó không sửa được.

### 10.4. Con trỏ chỉ dùng được một lần

Đi hết rồi thì không quay lại đầu được. Cần duyệt lần nữa thì xin con trỏ mới bằng `iterator()`. `Stream` cũng vậy.

---

## 11. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 11.1. Hai lần next trong một vòng

```java
import java.util.Iterator;
import java.util.List;
import java.util.NoSuchElementException;

public class Main {
    public static void main(String[] args) {
        Iterator<String> it = List.of("a", "bb", "c").iterator();
        try {
            while (it.hasNext()) {
                if (it.next().length() == 1) {
                    System.out.println("short: " + it.next());
                }
            }
        } catch (NoSuchElementException e) {
            System.out.println("NoSuchElementException");
        }
    }
}
```

**Kết quả:**

```text
short: bb
NoSuchElementException
```

Lỗi kinh điển. Mỗi `next()` là một **bước đi**, nên điều kiện kiểm tra `a` mà lại in ra `bb`. Tới `c` thì hết phần tử cho lần `next()` thứ hai. Cách đúng: `String s = it.next();` một lần ở đầu vòng, rồi dùng `s`.

### 11.2. Dùng chung một con trỏ

```java
import java.util.Iterator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> list = List.of(1, 2, 3);
        Iterator<Integer> outer = list.iterator();
        Iterator<Integer> inner = list.iterator();
        while (outer.hasNext()) {
            int a = outer.next();
            while (inner.hasNext()) {
                System.out.print(a + "" + inner.next() + " ");
            }
        }
        System.out.println();
    }
}
```

**Kết quả:**

```text
11 12 13
```

Con trỏ `inner` đi hết ngay ở vòng ngoài đầu tiên và không tự quay lại đầu. Muốn đủ 9 cặp thì tạo `inner` **bên trong** vòng ngoài. for-each lồng nhau tự làm việc đó cho bạn.

### 11.3. remove sai lúc

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class Main {
    static void attempt(String label, Runnable action) {
        try {
            action.run();
            System.out.println(label + ": ok");
        } catch (RuntimeException e) {
            System.out.println(label + ": " + e.getClass().getSimpleName());
        }
    }

    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
        Iterator<Integer> it = list.iterator();
        attempt("remove before next", it::remove);
        it.next();
        attempt("remove after next", it::remove);
        attempt("remove again", it::remove);

        Iterator<Integer> fixed = List.of(1, 2).iterator();
        fixed.next();
        attempt("remove on List.of", fixed::remove);
        System.out.println(list);
    }
}
```

**Kết quả:**

```text
remove before next: IllegalStateException
remove after next: ok
remove again: IllegalStateException
remove on List.of: UnsupportedOperationException
[2, 3]
```

**Giải thích từng dòng:** chưa `next()` thì chưa có phần tử nào "vừa đi qua" để xóa. Sau `next()` thì xóa được số 1. Xóa lần nữa thì lại không còn ai để xóa. Cuối cùng, danh sách của `List.of` không cho sửa nên con trỏ của nó cũng không cho xóa. Phương thức `attempt` chỉ để chạy thử một việc rồi in tên lỗi nếu có.

---

## 12. Ví dụ tổng hợp: cửa hàng trực tuyến tải từng trang

**Yêu cầu:** máy chủ có rất nhiều sản phẩm và chỉ trả về **từng trang**. Viết lớp `Catalog` sao cho:

- Người dùng chỉ việc viết `for (Product p : catalog)`, không cần biết gì về trang.
- Trang nào **cần tới mới tải**. Tìm được thứ cần rồi thì không tải tiếp.
- Đếm số lần đã gọi máy chủ, để thấy tiết kiệm được bao nhiêu.

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.NoSuchElementException;

record Product(int id, String name, int price) { }

class Server {
    private static final int PAGE_SIZE = 3;
    private final List<Product> all = new ArrayList<>();
    private int requests = 0;

    Server(int count) {
        for (int i = 1; i <= count; i++) {
            all.add(new Product(i, "item" + i, i * 37 % 100));
        }
    }

    List<Product> page(int number) {                         // giả lập một lần gọi mạng
        requests++;
        int from = Math.min(number * PAGE_SIZE, all.size());
        int to = Math.min(from + PAGE_SIZE, all.size());
        System.out.println("  [server] page " + number);
        return List.copyOf(all.subList(from, to));
    }

    int requests() {
        return requests;
    }
}

class Catalog implements Iterable<Product> {
    private final Server server;

    Catalog(Server server) {
        this.server = server;
    }

    @Override
    public Iterator<Product> iterator() {
        return new Iterator<>() {
            private int nextPage = 0;
            private Iterator<Product> current = List.<Product>of().iterator();   // con trỏ trong trang
            private boolean finished = false;

            @Override
            public boolean hasNext() {
                if (!current.hasNext() && !finished) {       // hết trang này: tải trang sau
                    List<Product> page = server.page(nextPage++);
                    current = page.iterator();
                    finished = page.isEmpty();               // trang rỗng nghĩa là hết hàng
                }
                return current.hasNext();
            }

            @Override
            public Product next() {
                if (!hasNext()) {
                    throw new NoSuchElementException();
                }
                return current.next();
            }
        };
    }
}

public class Main {
    static Product firstCheaperThan(Iterable<Product> products, int limit) {
        for (Product p : products) {
            if (p.price() < limit) {
                return p;                                    // thấy rồi thì dừng
            }
        }
        return null;
    }

    public static void main(String[] args) {
        Server big = new Server(1_000_000);
        System.out.println("found " + firstCheaperThan(new Catalog(big), 30));
        System.out.println("requests: " + big.requests() + " of more than 333333 pages");

        Server small = new Server(4);
        int count = 0;
        for (Product p : new Catalog(small)) {
            count++;
        }
        System.out.println("counted " + count + " products, requests: " + small.requests());
    }
}
```

**Kết quả:**

```text
  [server] page 0
found Product[id=3, name=item3, price=11]
requests: 1 of more than 333333 pages
  [server] page 0
  [server] page 1
  [server] page 2
counted 4 products, requests: 3
```

![Vòng lặp hỏi từng sản phẩm, con trỏ hết trang thì mới gọi máy chủ lấy trang kế tiếp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-catalog.png)

**Nhìn lại:**

- `firstCheaperThan` nhận `Iterable<Product>`. Đưa cho nó một `List` nằm sẵn trong máy hay một `Catalog` triệu sản phẩm trên mạng, nó không phân biệt được, và **không cần** phân biệt.
- Cửa hàng có một triệu sản phẩm mà chỉ tải một trang, vì `return` làm vòng lặp dừng và không ai hỏi `hasNext()` nữa.
- `hasNext()` ở đây có tải trang, tức là có làm việc bên trong. Nhưng gọi nhiều lần liên tiếp vẫn cho cùng câu trả lời và **không bỏ sót** phần tử nào. Quy tắc ở mục 5.1 vẫn được giữ.
- Con trỏ lồng con trỏ: con trỏ lớn đi qua các trang, con trỏ nhỏ `current` đi trong một trang.

Đây là cách các thư viện gọi API có phân trang (GitHub, AWS, Google Drive) vẫn làm bên trong.

**Tự thử thêm:** lần duyệt cuối tốn thêm một lần gọi chỉ để biết là đã hết. Hãy tránh nó bằng cách coi trang **không đầy** là trang cuối cùng. Rồi nghĩ xem khi số sản phẩm chia hết cho 3 thì sao.

---

## 13. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Gọi `list.remove(x)` trong for-each | `ConcurrentModificationException`, hoặc bỏ sót. Dùng `removeIf` |
| 2 | Gọi `it.next()` hai lần trong một vòng | Bỏ qua phần tử, hoặc `NoSuchElementException`. Cất vào biến |
| 3 | Gọi `it.remove()` trước `next()`, hoặc hai lần | `IllegalStateException` |
| 4 | Dùng lại con trỏ đã đi hết | Vòng lặp không chạy lần nào. Gọi `iterator()` lại |
| 5 | Để biến vị trí trong lớp `Iterable` | Hai vòng lặp lồng nhau đạp lên nhau |
| 6 | Viết `hasNext()` có bước tới | Gọi hai lần là mất phần tử |
| 7 | `next()` trả về `null` khi hết | Người dùng không biết là hết. Ném `NoSuchElementException` |
| 8 | Bắt `ConcurrentModificationException` rồi chạy tiếp | Dữ liệu đã dở dang. Sửa cách duyệt |
| 9 | Tưởng lỗi đó chỉ xảy ra khi có nhiều luồng | Một luồng cũng bị |
| 10 | `it.remove()` hàng loạt trên `ArrayList` lớn | Chậm. Dùng `removeIf` |
| 11 | Duyệt `LinkedList` bằng `get(i)` | Chậm hơn hàng trăm lần. Dùng for-each |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - **`Iterable`** duyệt được, biết tạo con trỏ. **`Iterator`** là con trỏ, nhớ vị trí, dùng một lần.
> - `hasNext()` chỉ hỏi. `next()` bước tới và trả về. `remove()` xóa phần tử vừa trả về.
> - for-each được dịch thành `iterator()`, `hasNext()`, `next()`. Với mảng thì thành vòng lặp có chỉ số.
> - Xóa khi duyệt: ưu tiên **`removeIf`**, cần làm thêm việc khác thì `it.remove()`.
> - **Fail-fast**: con trỏ so `modCount` với con số đã chép. Lệch thì ném `ConcurrentModificationException`, dù chỉ có một luồng.
> - Tự viết: cài đặt `Iterable`, trả về con trỏ **mới** mỗi lần.
> - Con trỏ có thể **lười**: tính hoặc tải phần tử đúng lúc được hỏi.
> - Mẹo phỏng vấn: khi cần nhìn trước thì **để dành một phần tử**.

---

## 15. Nhìn lại cả 17 bài

Chúc mừng, bạn đã đi hết phần Collections. Mục này gói lại những gì cần mang theo.

### 15.1. Chọn collection trong ba câu hỏi

![Ba câu hỏi: tra theo khóa hay chứa từng phần tử, có được trùng không, có cần thứ tự gì không](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/17-big-picture.png)

| Bạn cần | Dùng | Học ở |
| :--- | :--- | :--- |
| Danh sách, lấy theo vị trí | `ArrayList` | [Bài 3](./03-array-list.md) |
| Ngăn xếp, hàng đợi | `ArrayDeque` | [Bài 5](./05-stack.md), [bài 6](./06-queue-and-deque.md) |
| Luôn lấy phần tử nhỏ nhất hoặc gấp nhất | `PriorityQueue` | [Bài 7](./07-priority-queue.md) |
| Không trùng, hỏi "có không?" | `HashSet` | [Bài 10](./10-hash-set.md) |
| Không trùng, giữ thứ tự thêm | `LinkedHashSet` | [Bài 11](./11-linked-hash-set.md) |
| Không trùng, sắp xếp, tìm gần nhất | `TreeSet` | [Bài 12](./12-tree-set.md) |
| Tra theo khóa | `HashMap` | [Bài 14](./14-hash-map.md) |
| Tra theo khóa, giữ thứ tự, bộ nhớ đệm | `LinkedHashMap` | [Bài 15](./15-linked-hash-map.md) |
| Tra theo bậc, theo khoảng | `TreeMap` | [Bài 16](./16-tree-map.md) |

### 15.2. Tốc độ, một bảng cho tất cả

| | Tìm | Thêm | Xóa | Thứ tự khi duyệt |
| :--- | :---: | :---: | :---: | :--- |
| `ArrayList` | `O(1)` theo vị trí, `O(n)` theo giá trị | `O(1)` ở cuối, `O(n)` ở giữa | `O(n)` | Vị trí |
| `LinkedList` | `O(n)` | `O(1)` ở hai đầu | `O(1)` ở hai đầu | Vị trí |
| `ArrayDeque` | `O(n)` | `O(1)` ở hai đầu | `O(1)` ở hai đầu | Từ đầu tới cuối |
| `PriorityQueue` | Xem nhỏ nhất `O(1)` | `O(log n)` | Lấy nhỏ nhất `O(log n)` | Không theo thứ tự |
| `HashSet`, `HashMap` | `O(1)` | `O(1)` | `O(1)` | Không hứa |
| `LinkedHashSet`, `LinkedHashMap` | `O(1)` | `O(1)` | `O(1)` | Lúc thêm |
| `TreeSet`, `TreeMap` | `O(log n)` | `O(log n)` | `O(log n)` | Tăng dần |

### 15.3. Mười câu phỏng vấn nên trả lời được

1. `ArrayList` và `LinkedList` khác nhau thế nào, vì sao thường chọn `ArrayList`? ([bài 4](./04-linked-list.md))
2. `ArrayList` lớn lên bằng cách nào? ([bài 3](./03-array-list.md))
3. Vì sao ghi đè `equals` thì phải ghi đè `hashCode`? ([bài 8](./08-equals-and-hash-code.md))
4. Bên trong `HashMap`, `put` đi qua những bước nào? ([bài 14](./14-hash-map.md#31-sáu-bước-của-put))
5. Load factor là gì, vì sao là 0,75? ([bài 10](./10-hash-set.md#41-load-factor))
6. Khi nào một ngăn của `HashMap` thành cây? ([bài 14](./14-hash-map.md#43-khi-một-ngăn-hóa-thành-cây))
7. `HashMap`, `Hashtable`, `ConcurrentHashMap` khác nhau thế nào? ([bài 14](./14-hash-map.md#93-hashmap-hashtable-concurrenthashmap))
8. Thiết kế LRU Cache. ([bài 15](./15-linked-hash-map.md#5-tự-viết-lru-bài-phỏng-vấn-kinh-điển))
9. `HashSet`, `LinkedHashSet`, `TreeSet` khác nhau thế nào? ([bài 11](./11-linked-hash-set.md#7-so-sánh-ba-loại-set))
10. Fail-fast là gì, xóa khi đang duyệt thế nào cho đúng? (bài này, [mục 3](#3-xóa-trong-lúc-duyệt) và [mục 4](#4-fail-fast-vì-sao-con-trỏ-biết-mà-dừng))

> [!TIP]
> **Cách ôn cả phần trong một tuần:** mỗi ngày đọc lại **Tóm tắt nhanh** của ba bài và tự trả lời to thành tiếng 10 câu hỏi ôn tập bất kỳ. Câu nào vấp thì mới mở lại mục tương ứng. Ngày cuối thử viết ra giấy: `HashMap` thu nhỏ, LRU, và một `Iterator`.

---

## 16. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 16.1. Dễ: Đoán kết quả: con trỏ đang ở đâu?

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));
        Iterator<Integer> it = list.iterator();
        while (it.hasNext()) {
            int x = it.next();
            if (x % 2 == 0) {
                it.remove();
            }
        }
        System.out.println(list + " " + it.hasNext());

        Iterator<Integer> a = list.iterator();
        Iterator<Integer> b = list.iterator();
        a.next();
        a.next();
        System.out.println(a.next() + " " + b.next());
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`it.remove()` xóa phần tử vừa lấy ra. Mỗi lần gọi `iterator()` là một con trỏ mới, bắt đầu lại từ đầu.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
[1, 3, 5] false
5 1
```

Hai con trỏ `a` và `b` trên cùng danh sách đi độc lập với nhau. Nhờ vậy hai vòng for-each lồng nhau trên cùng một danh sách vẫn chạy đúng.

</details>

### 16.2. Vừa: Đi cách bước

Viết lớp `EveryNth<T>` cài đặt `Iterable<T>`: bọc một `List` và chỉ đưa ra phần tử thứ 0, `n`, `2n`... để dùng được trong for-each.

**Kết quả cần in ra** cho `[a, b, c, d, e, f, g]` với `n = 3`, duyệt hai lần:

```text
Round 1: a d g
Round 2: a d g
```

<details>
<summary><b>Gợi ý</b></summary>

Vị trí hiện tại phải nằm trong **`Iterator`**, không phải trong `EveryNth`. Nếu đặt nhầm thì lần duyệt thứ hai không in gì cả.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Iterator;
import java.util.List;
import java.util.NoSuchElementException;

class EveryNth<T> implements Iterable<T> {
    private final List<T> source;
    private final int step;

    EveryNth(List<T> source, int step) {
        this.source = source;
        this.step = step;
    }

    @Override
    public Iterator<T> iterator() {
        return new Iterator<>() {
            private int index = 0;

            @Override
            public boolean hasNext() {
                return index < source.size();
            }

            @Override
            public T next() {
                if (!hasNext()) {
                    throw new NoSuchElementException();
                }
                T value = source.get(index);
                index += step;
                return value;
            }
        };
    }
}

public class Main {
    public static void main(String[] args) {
        EveryNth<String> view = new EveryNth<>(List.of("a", "b", "c", "d", "e", "f", "g"), 3);
        for (int round = 1; round <= 2; round++) {
            StringBuilder line = new StringBuilder("Round " + round + ":");
            for (String s : view) {
                line.append(" ").append(s);
            }
            System.out.println(line);
        }
    }
}
```

`hasNext()` chỉ nhìn, không thay đổi gì, nên gọi bao nhiêu lần cũng được. `next()` mới là phương thức đẩy con trỏ đi.

</details>

### 16.3. Khó: Trải phẳng danh sách lồng nhau

Viết `Iterator<T>` duyệt qua một `List<List<T>>` như thể nó là một danh sách phẳng. Danh sách con có thể **rỗng**. Không được chép dữ liệu ra danh sách mới.

**Kết quả cần in ra** cho `[[], [1, 2], [], [3], []]`:

```text
1
2
3
```

<details>
<summary><b>Gợi ý</b></summary>

Giữ hai con trỏ: con trỏ ngoài đi qua các danh sách con, con trỏ trong đi qua từng phần tử. Trong `hasNext()`, khi con trỏ trong đã hết thì chuyển sang danh sách con kế tiếp, lặp tới khi gặp một danh sách không rỗng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Collections;
import java.util.Iterator;
import java.util.List;
import java.util.NoSuchElementException;

class FlatIterator<T> implements Iterator<T> {
    private final Iterator<List<T>> outer;
    private Iterator<T> inner = Collections.emptyIterator();

    FlatIterator(List<List<T>> lists) {
        this.outer = lists.iterator();
    }

    @Override
    public boolean hasNext() {
        while (!inner.hasNext() && outer.hasNext()) {
            inner = outer.next().iterator();
        }
        return inner.hasNext();
    }

    @Override
    public T next() {
        if (!hasNext()) {
            throw new NoSuchElementException();
        }
        return inner.next();
    }
}

public class Main {
    public static void main(String[] args) {
        List<List<Integer>> lists = List.of(List.of(), List.of(1, 2), List.of(), List.of(3), List.of());
        Iterator<Integer> it = new FlatIterator<>(lists);
        while (it.hasNext()) {
            System.out.println(it.next());
        }
    }
}
```

Dùng `if` thay cho `while` trong `hasNext()` là lỗi kinh điển: gặp hai danh sách rỗng liên tiếp thì dừng sớm. Ở đây `hasNext()` có đổi trạng thái bên trong, nhưng gọi nhiều lần vẫn cho cùng một câu trả lời và không bỏ mất phần tử nào, nên vẫn đúng luật.

</details>

---

## 17. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> <code>Iterator</code> là gì?</summary>

Một con trỏ đi qua từng phần tử của collection, nhớ mình đang ở đâu, mà người dùng không cần biết dữ liệu được lưu thế nào.

</details>

<details>
<summary><b>Câu 2:</b> <code>Iterable</code> và <code>Iterator</code> khác nhau thế nào?</summary>

`Iterable` là thứ duyệt được, có phương thức `iterator()` để tạo con trỏ. `Iterator` là chính con trỏ đó, có `hasNext()` và `next()`.

</details>

<details>
<summary><b>Câu 3:</b> <code>hasNext()</code> có làm con trỏ di chuyển không?</summary>

Không. Nó chỉ hỏi, gọi nhiều lần vẫn đứng yên. Chỉ `next()` mới bước đi. Gọi `next()` hai lần trong một vòng là lỗi hay gặp, vì bỏ sót một nửa phần tử.

</details>

<details>
<summary><b>Câu 4:</b> <code>next()</code> làm những việc gì?</summary>

Bước qua một phần tử và trả về phần tử đó. Hết phần tử thì ném `NoSuchElementException`.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao hai vòng for-each lồng nhau trên cùng một danh sách không ảnh hưởng nhau?</summary>

Vì mỗi vòng gọi `iterator()` và nhận một con trỏ riêng, có vị trí riêng.

</details>

<details>
<summary><b>Câu 6:</b> Con trỏ đi hết rồi có dùng lại được không?</summary>

Không. Phải gọi `iterator()` để lấy con trỏ mới. Nó giống tấm vé một lượt. for-each mỗi lần chạy đều tự xin con trỏ mới nên bạn không để ý.

</details>

### for-each

<details>
<summary><b>Câu 7:</b> for-each trên <code>List</code> được dịch thành gì?</summary>

Gọi `iterator()` một lần, rồi lặp `hasNext()` và `next()`. Vì vậy xóa phần tử bằng `list.remove(...)` trong for-each là sửa sau lưng con trỏ, và bị `ConcurrentModificationException`.

</details>

<details>
<summary><b>Câu 8:</b> for-each trên mảng được dịch thành gì?</summary>

Vòng lặp có chỉ số, vì mảng không phải `Iterable`. Hai cách viết trông giống hệt nhau nhưng bên trong khác hẳn. Mảng cũng không bao giờ có `ConcurrentModificationException`.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không viết được <code>for (... : map)</code>?</summary>

Vì `Map` không phải `Iterable`. Phải duyệt `entrySet()`, `keySet()` hoặc `values()`.

</details>

<details>
<summary><b>Câu 10:</b> Khi nào phải viết <code>Iterator</code> bằng tay thay cho for-each?</summary>

Khi cần xóa trong lúc duyệt, đi song song hai collection, hoặc dừng rồi đi tiếp.

</details>

<details>
<summary><b>Câu 11:</b> Lớp của bạn cần làm gì để dùng được trong for-each?</summary>

Cài đặt `Iterable<T>` và viết phương thức `iterator()`. Phương thức đó trả về một `Iterator<T>` mới mỗi lần được gọi, để hai vòng lặp lồng nhau không giẫm chân nhau.

</details>

### Xóa khi duyệt

<details>
<summary><b>Câu 12:</b> Vì sao gọi <code>list.remove(x)</code> trong for-each là sai?</summary>

Vì con trỏ không biết danh sách đã đổi, dẫn tới `ConcurrentModificationException` hoặc bỏ sót phần tử.

</details>

<details>
<summary><b>Câu 13:</b> Kể các cách xóa đúng trong lúc duyệt.</summary>

`removeIf`, `iterator.remove()`, hoặc tạo danh sách mới chỉ gồm phần tử muốn giữ.

</details>

<details>
<summary><b>Câu 14:</b> <code>it.remove()</code> xóa phần tử nào?</summary>

Phần tử vừa được `next()` trả về. Vì vậy phải gọi `next()` trước đã. Đây là cách xóa an toàn trong lúc duyệt bằng tay.

</details>

<details>
<summary><b>Câu 15:</b> Khi nào <code>it.remove()</code> ném <code>IllegalStateException</code>?</summary>

Khi chưa gọi `next()`, hoặc đã xóa rồi mà gọi thêm lần nữa. Quy tắc: mỗi lần `next()` chỉ được `remove()` nhiều nhất một lần.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao <code>removeIf</code> nhanh hơn <code>it.remove()</code> nhiều lần trên <code>ArrayList</code>?</summary>

`it.remove()` dồn mảng sau mỗi lần xóa. `removeIf` chỉ dồn một lần cho tất cả.

</details>

### Fail-fast

<details>
<summary><b>Câu 17:</b> Fail-fast là gì?</summary>

Phát hiện collection bị sửa trong lúc duyệt thì ném lỗi ngay, thay vì cho kết quả sai.

</details>

<details>
<summary><b>Câu 18:</b> Con trỏ phát hiện bằng cách nào?</summary>

So `modCount` của collection với con số đã chép lại lúc con trỏ được tạo.

</details>

<details>
<summary><b>Câu 19:</b> <code>ConcurrentModificationException</code> có cần nhiều luồng mới xảy ra không?</summary>

Không. Một luồng vừa duyệt vừa sửa là đủ. Chữ "concurrent" ở đây nghĩa là "đang duyệt mà lại sửa". Phần lớn lần gặp lỗi này đều chỉ có một luồng.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao xóa phần tử áp chót trong for-each lại không báo lỗi?</summary>

Kích thước giảm vừa bằng vị trí con trỏ nên `hasNext()` trả về `false`, `next()` không được gọi để kiểm tra. Phần tử cuối bị bỏ sót.

</details>

<details>
<summary><b>Câu 21:</b> <code>CopyOnWriteArrayList</code> cư xử thế nào khi bị sửa lúc đang duyệt?</summary>

Con trỏ duyệt trên bản chụp lúc bắt đầu, không ném lỗi và không thấy phần tử mới.

</details>

<details>
<summary><b>Câu 22:</b> Con trỏ của <code>ConcurrentHashMap</code> thì sao?</summary>

Nhất quán yếu: không ném lỗi, đi tiếp, có thể thấy hoặc không thấy thay đổi.

</details>

### Tự viết

<details>
<summary><b>Câu 23:</b> Ba quy tắc khi tự viết <code>Iterator</code> là gì?</summary>

`hasNext()` không đổi vị trí, `next()` ném `NoSuchElementException` khi hết, `iterator()` trả về con trỏ mới mỗi lần.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao không nên để biến vị trí trong lớp <code>Iterable</code>?</summary>

Vì mọi vòng lặp sẽ dùng chung một vị trí và làm hỏng lẫn nhau.

</details>

<details>
<summary><b>Câu 25:</b> Duyệt lười là gì, lợi ở đâu?</summary>

Chỉ tính hoặc tải phần tử khi được hỏi. Nhờ vậy duyệt được dãy vô hạn, dữ liệu rất lớn, và dừng sớm thì tiết kiệm phần còn lại.

</details>

<details>
<summary><b>Câu 26:</b> Viết con trỏ có <code>peek()</code> thế nào?</summary>

Lấy sẵn một phần tử để dành. `peek()` trả về nó, `next()` trả về rồi đánh dấu là hết để dành.

</details>

<details>
<summary><b>Câu 27:</b> Con trỏ duyệt cây tìm kiếm theo thứ tự tăng dần cần cấu trúc nào?</summary>

Một ngăn xếp giữ các nút đang chờ. Bộ nhớ bằng chiều cao của cây.

</details>

### Mở rộng

<details>
<summary><b>Câu 28:</b> <code>ListIterator</code> hơn <code>Iterator</code> ở những điểm nào?</summary>

Đi lui được, biết vị trí, và thêm, thay được trong lúc duyệt. Chỉ dùng cho `List`.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao <code>Iterator</code> không có <code>add</code>?</summary>

Vì với tập hợp băm hay cây, vị trí do mã băm hoặc phép so sánh quyết định, nên chen vào đúng chỗ con trỏ là vô nghĩa.

</details>

<details>
<summary><b>Câu 30:</b> Iterator Pattern giải quyết vấn đề gì?</summary>

Tách việc duyệt ra khỏi việc lưu trữ, nên code bên ngoài duyệt được mọi cấu trúc theo cùng một cách.

</details>

---

| [« Bài 16: Bảng tra cứu sắp xếp (TreeMap)](./16-tree-map.md) | [Về đầu trang](#bài-17-con-trỏ-duyệt-iterator) | [Phần Exceptions: Làm quen với ngoại lệ »](../exceptions/01-overview.md) |
| :--- | :---: | ---: |
