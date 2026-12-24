# Bài 14: Bảng tra cứu băm (HashMap)

> **Java Core · Collections · Bài 14/17**
>
> "Bên trong `HashMap` hoạt động thế nào?" có lẽ là câu hỏi phỏng vấn Java được hỏi nhiều nhất. [Bài 10](./10-hash-set.md) đã cho bạn quá nửa câu trả lời: các ngăn, va chạm, load factor. Bài này ghép nốt phần còn lại: một cặp được cất ra sao, `put` và `get` đi từng bước nào, vì sao một `hashCode` dở có thể làm chương trình chậm đi cả nghìn lần, và vì sao hai luồng dùng chung một `HashMap` thì mất dữ liệu.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể lại trọn vẹn đường đi của `put` và `get`, từng bước một
- [x] Phân biệt băm tốt và băm dở, có số đo chứng minh
- [x] Khi nào một ngăn biến thành cây, và vì sao con số lại là 8
- [x] Tự viết một `HashMap` thu nhỏ
- [x] Vì sao `HashMap` không dùng được cho nhiều luồng, và thay bằng gì
- [x] Giải ba bài phỏng vấn kinh điển bằng `HashMap`

**Bản đồ bài học:**

```mermaid
mindmap
  root((HashMap))
    Bên trong
      Mảng các ngăn
      Nút gồm khóa và giá trị
    Đường đi
      Tính mã băm
      Tính số ngăn
      So equals
      Ghi đè hoặc nối
    Va chạm
      Danh sách nối
      Cây khi quá 8
    Lớn lên
      Đầy 75 phần trăm
      Gấp đôi
    Nhiều luồng
      Mất cập nhật
      ConcurrentHashMap
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Học thuộc **một** thứ thôi: [sáu bước của `put`](#31-sáu-bước-của-put). Kể trôi chảy được sáu bước đó là trả lời được quá nửa các câu hỏi về `HashMap`.
> 2. Khi dạy, dùng bãi giữ xe ở phần mở đầu. Cho cả lớp đọc hai số cuối biển số xe nhà mình, chia vào 10 ngăn. Sau đó chia lại theo **hai số đầu**, và cả lớp sẽ thấy ngay thế nào là băm dở.
> 3. Chưa đọc [bài 10](./10-hash-set.md) thì đọc trước. Bài này không giảng lại cách tính số ngăn từ đầu.

> [!NOTE]
> **Kiến thức cần có trước:** [Map](./13-map.md), [HashSet](./10-hash-set.md) và [equals, hashCode](./08-equals-and-hash-code.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [HashMap là gì?](#1-hashmap-là-gì)
2. [Bên trong có gì?](#2-bên-trong-có-gì)
3. [Đường đi của put và get](#3-đường-đi-của-put-và-get)
4. [Băm tốt và băm dở](#4-băm-tốt-và-băm-dở)
5. [Lớn lên](#5-lớn-lên)
6. [Tự viết một HashMap thu nhỏ](#6-tự-viết-một-hashmap-thu-nhỏ)
7. [Tốc độ](#7-tốc-độ)
8. [Dùng cho đúng](#8-dùng-cho-đúng)
9. [Nhiều luồng cùng dùng](#9-nhiều-luồng-cùng-dùng)
10. [Bài toán](#10-bài-toán)
11. [Những câu hỏi đào sâu](#11-những-câu-hỏi-đào-sâu)
12. [Đoán kết quả](#12-đoán-kết-quả)
13. [Ví dụ tổng hợp: phần mềm bãi giữ xe](#13-ví-dụ-tổng-hợp-phần-mềm-bãi-giữ-xe)
14. [Lỗi thường gặp](#14-lỗi-thường-gặp)
15. [Tóm tắt nhanh](#15-tóm-tắt-nhanh)
16. [Bài tập thực hành](#16-bài-tập-thực-hành)
17. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bãi giữ xe trường đại học có 10 hàng, đánh số 0 tới 9. Bác bảo vệ đặt quy tắc: xe đậu vào hàng theo **số cuối của biển số**. Xe `59-X1 234.56` vào hàng 6. Lúc bạn ra lấy xe, bác nhìn biển số trên vé, đi thẳng tới hàng 6, ngó vài chiếc là thấy.

Bãi bên cạnh cũng có 10 hàng, nhưng quy tắc là theo **số đầu của biển số**. Nghe cũng hợp lý. Chỉ có điều xe ở TP.HCM hầu hết bắt đầu bằng số 5, nên **500 chiếc chen nhau trong hàng 5**, chín hàng kia trống trơn. Muốn tìm xe phải đi qua 500 chiếc.

Hai bãi cùng số hàng, cùng số xe. Khác nhau đúng một thứ: **quy tắc chọn hàng**.

Trong `HashMap`, quy tắc đó chính là `hashCode`. Biển số là khóa, chiếc xe là giá trị, hàng là ngăn.

![Hai bãi xe: chia theo số cuối thì mỗi hàng vài chiếc, chia theo số đầu thì cả bãi dồn vào hàng 5](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/14-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Bảng (table)** | Mảng các ngăn | Cả bãi xe |
| **Ngăn (bucket)** | Một ô của mảng | Một hàng xe |
| **Nút (node)** | Một cặp khóa và giá trị, kèm mã băm | Một chiếc xe có gắn biển số |
| **Va chạm** | Hai khóa khác nhau vào cùng ngăn | Hai xe cùng số cuối |
| **Hàm băm tốt** | Trải khóa đều ra các ngăn | Chia theo số cuối |
| **Hóa cây (treeify)** | Ngăn quá đông thì đổi danh sách thành cây | Hàng quá dài thì sắp lại theo thứ tự |
| **Load factor** | Mức đầy cho phép, mặc định 0,75 | "Đầy ba phần tư là mở bãi mới" |
| **Tranh chấp (race condition)** | Hai luồng cùng sửa một thứ và đạp lên nhau | Hai bảo vệ cùng ghi một dòng sổ |
| **Ghi nhớ kết quả (memoization)** | Tính rồi thì cất lại, lần sau khỏi tính | Ghi đáp án ra giấy nháp |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4.1, 8 | Kể được `put` và `get` đi từng bước ra sao |
| **Lần hai** | 4.2, 4.3, 5, 6, 7, 9.1, 9.2, 10, 13 | Hiểu băm tốt và dở, tự viết được, dùng đúng khi nhiều luồng |
| **Khi ôn phỏng vấn** | 4.4, 9.3, 11, 12 | Trả lời các câu hỏi đào sâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#16-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. HashMap là gì?

### 1.1. Đặc điểm

| Đặc điểm | |
| :--- | :--- |
| Khóa trùng | Không, `put` lần sau ghi đè giá trị |
| Thứ tự | Không hứa gì, và có thể thay đổi |
| `put`, `get`, `remove`, `containsKey` | `O(1)` trung bình |
| `null` | Một khóa `null`, giá trị `null` bao nhiêu cũng được |
| Khóa cần có | `equals` và `hashCode` đúng |
| An toàn khi nhiều luồng cùng sửa | Không |

### 1.2. Cách tạo

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> usual = new HashMap<>();
        Map<String, Integer> copied = new HashMap<>(Map.of("a", 1));
        Map<String, Integer> planned = HashMap.newHashMap(1000);     // sắp chứa khoảng 1000 cặp

        usual.put(null, 0);                                          // khóa null: được một
        usual.put("x", null);
        System.out.println(usual + " " + copied + " " + planned.size());
    }
}
```

**Kết quả:**

```text
{null=0, x=null} {a=1} 0
```

Giống `HashSet`, số truyền vào `new HashMap<>(1000)` là số **ngăn**, còn `HashMap.newHashMap(1000)` (từ Java 19) nhận số **cặp** dự kiến. Lý do ở [bài 10, mục 4.3](./10-hash-set.md#43-đặt-trước-sức-chứa).

---

## 2. Bên trong có gì?

### 2.1. Một mảng, mỗi ô là một ngăn

Rút gọn từ mã nguồn JDK:

```java
public class HashMap<K, V> {
    Node<K, V>[] table;          // các ngăn, số ngăn luôn là lũy thừa của 2
    int size;                    // đang có bao nhiêu cặp
    int threshold;               // vượt số này thì tăng gấp đôi
    final float loadFactor;      // mặc định 0.75
    int modCount;                // đếm số lần sửa cấu trúc

    static class Node<K, V> {
        final int hash;          // mã băm, nhớ sẵn
        final K key;
        V value;                 // không final: put có thể ghi đè
        Node<K, V> next;         // người kế tiếp trong cùng ngăn
    }
}
```

![Mảng các ngăn, mỗi nút giữ mã băm, khóa, giá trị và mũi tên tới nút kế tiếp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/14-inside.png)

Hãy để ý chữ `final`: khóa và mã băm **không bao giờ đổi**, chỉ giá trị đổi được. Vì vậy `HashMap` không hề biết nếu bạn lén sửa nội dung của khóa, và cũng không tự xếp lại.

### 2.2. Ba bước tìm ngăn, nhắc lại

| Bước | Công thức | Để làm gì |
| :---: | :--- | :--- |
| 1 | `h = key.hashCode()` | Biến khóa thành số |
| 2 | `h = h ^ (h >>> 16)` | Trộn nửa trên xuống nửa dưới |
| 3 | `i = h & (n - 1)` | Lấy số ngăn, `n` là số ngăn |

Khóa `null` không gọi được `hashCode`, nên được quy ước có mã băm là 0, luôn nằm ở ngăn 0. Chi tiết và ví dụ tính tay ở [bài 10, mục 3.1](./10-hash-set.md#31-từ-phần-tử-tới-số-ngăn).

---

## 3. Đường đi của put và get

### 3.1. Sáu bước của put

![Sáu bước của put: tính băm, tìm ngăn, trống thì đặt vào, trùng khóa thì ghi đè, không trùng thì nối vào, cuối cùng xem có cần lớn lên](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/14-put-steps.png)

1. **Tính mã băm** của khóa, rồi trộn bit.
2. Bảng chưa có thì **tạo bảng** 16 ngăn. Tính số ngăn.
3. Ngăn **trống**: tạo nút mới, đặt vào. Sang bước 6.
4. Ngăn **có người**: đi qua từng nút. Nút nào có **cùng mã băm và `equals`** thì đó là khóa cũ: **ghi đè giá trị**, trả về giá trị cũ, kết thúc.
5. Đi hết mà không gặp: **nối nút mới vào cuối**. Nếu ngăn vượt 8 nút thì cân nhắc đổi thành cây.
6. Tăng `size`. Vượt ngưỡng thì **tăng gấp đôi số ngăn** và chia lại. Trả về `null`.

### 3.2. Ghi đè: thay giá trị, giữ khóa cũ

Bước 4 có một chi tiết ít người để ý:

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    record Name(String text) {
        @Override
        public boolean equals(Object o) {
            return o instanceof Name n && n.text.equalsIgnoreCase(text);
        }

        @Override
        public int hashCode() {
            return text.toLowerCase().hashCode();
        }
    }

    public static void main(String[] args) {
        Map<Name, Integer> scores = new HashMap<>();
        scores.put(new Name("An"), 7);
        Integer old = scores.put(new Name("AN"), 9);        // bằng nhau theo equals
        System.out.println(old + " " + scores);
    }
}
```

**Kết quả:**

```text
7 {Name[text=An]=9}
```

Giá trị thành 9, nhưng khóa vẫn là đối tượng `An` ban đầu. Muốn thay cả khóa thì `remove` rồi `put`.

### 3.3. get đi con đường ngắn hơn

1. Tính mã băm, tính số ngăn.
2. Ngăn trống: trả về `null`.
3. Đi qua từng nút trong ngăn: **so mã băm trước** (chỉ là so hai số `int`), khớp rồi mới gọi `equals`.
4. Thấy thì trả về giá trị. Đi hết thì trả về `null`.

![get 33: tới ngăn 1, lướt qua hai nút khác mã băm, chỉ gọi equals ở nút cùng mã băm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/14-get.png)

Hãy xem tận mắt `equals` được gọi mấy lần:

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    static int equalsCalls = 0;

    record Plate(int number) {
        @Override
        public boolean equals(Object o) {
            equalsCalls++;
            return o instanceof Plate p && p.number == number;
        }

        @Override
        public int hashCode() {
            return number;
        }
    }

    public static void main(String[] args) {
        Map<Plate, String> parked = new HashMap<>();
        for (int i = 0; i < 100_000; i++) {
            parked.put(new Plate(i), "bike " + i);
        }
        System.out.println("after 100000 put: " + equalsCalls);
        System.out.println(parked.get(new Plate(77_777)) + ", equals calls: " + equalsCalls);
        System.out.println(parked.get(new Plate(-5)) + ", equals calls: " + equalsCalls);
    }
}
```

**Kết quả:**

```text
after 100000 put: 0
bike 77777, equals calls: 1
null, equals calls: 1
```

Tìm một chiếc xe trong 100.000 chiếc, `equals` chỉ được gọi **một lần**. Tìm chiếc không có thì không cần gọi lần nào.

---

## 4. Băm tốt và băm dở

### 4.1. Cùng một bãi xe, hai quy tắc

Viết lại câu chuyện mở đầu thành code. Chia 1.000 biển số vào 16 ngăn theo hai quy tắc:

```java
import java.util.TreeMap;
import java.util.Map;
import java.util.function.ToIntFunction;

public class Main {
    static Map<Integer, Integer> spread(ToIntFunction<String> rule) {
        Map<Integer, Integer> perBucket = new TreeMap<>();
        for (int i = 0; i < 1000; i++) {
            String plate = "59-X1 " + (10000 + i * 37);
            int h = rule.applyAsInt(plate);
            perBucket.merge((h ^ (h >>> 16)) & 15, 1, Integer::sum);
        }
        return perBucket;
    }

    public static void main(String[] args) {
        System.out.println("whole plate: " + spread(String::hashCode));
        System.out.println("first 2:     " + spread(p -> p.substring(0, 2).hashCode()));
    }
}
```

**Kết quả:**

```text
whole plate: {0=63, 1=67, 2=52, 3=53, 4=66, 5=59, 6=68, 7=73, 8=63, 9=65, 10=62, 11=60, 12=62, 13=56, 14=62, 15=69}
first 2:     {4=1000}
```

Dùng cả biển số thì mỗi ngăn trên dưới 60 chiếc. Dùng hai ký tự đầu thì cả 1.000 chiếc chung một ngăn.

### 4.2. Cái giá đo được

Thêm 20.000 khóa rồi tìm lại, với ba kiểu khóa:

| Khóa | Thời gian |
| :--- | ---: |
| `hashCode` tốt | Khoảng 2 mili giây |
| `hashCode` luôn trả về 7, khóa **có** `Comparable` | Khoảng 6 mili giây |
| `hashCode` luôn trả về 7, khóa **không** `Comparable` | Khoảng **2.000 mili giây** |

![Băm tốt 2 ms, băm dở nhưng so sánh được 6 ms, băm dở và không so sánh được 2.000 ms](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/14-bad-hash-cost.png)

Cả ba đều cho **kết quả đúng**. Đó mới là điều nguy hiểm: `hashCode` dở không gây lỗi, nó chỉ làm chương trình chậm dần khi dữ liệu nhiều lên.

Dòng giữa được cứu nhờ **hóa cây**.

### 4.3. Khi một ngăn hóa thành cây

Từ Java 8, ngăn quá đông thì danh sách nối được đổi thành **cây đỏ đen**, đúng loại cây ở [bài TreeSet](./12-tree-set.md#44-cây-đỏ-đen-làm-gì). Có hai điều kiện, phải đủ cả hai:

- Ngăn đó có **hơn 8** nút.
- Bảng có **ít nhất 64** ngăn. Chưa đủ thì tăng gấp đôi số ngăn trước, vì có thể chỉ do bảng còn nhỏ.

Mình thêm lần lượt các khóa có cùng mã băm và nhìn vào bên trong bằng công cụ gỡ lỗi:

| Thêm khóa thứ | Số ngăn | Ngăn đó là |
| :---: | :---: | :--- |
| 1 tới 8 | 16 | Danh sách |
| 9 | 32 | Danh sách, quá 8 nhưng bảng còn nhỏ nên tăng ngăn |
| 10 | 64 | Danh sách, lại tăng ngăn |
| 11 | 64 | **Cây** |

![Khóa thứ 9 và 10 làm bảng tăng ngăn, khóa thứ 11 làm danh sách đổi thành cây](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/14-treeify.png)

Trong cây, các khóa được xếp theo **mã băm** trước. Bằng nhau thì dùng `compareTo` nếu khóa là `Comparable`. Không so sánh được thì cây vẫn có, nhưng lúc tìm có thể phải dò cả hai nhánh, nên dòng cuối của bảng trên vẫn chậm.

Khi bảng chia lại mà nhánh cây chỉ còn 6 nút trở xuống, nó đổi về danh sách. Khoảng cách giữa 8 và 6 để tránh cảnh đổi qua đổi lại liên tục.

### 4.4. Vì sao là 8?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Vì với `hashCode` tốt, một ngăn có 8 nút gần như **không bao giờ xảy ra**. Mình thêm 750.000 số ngẫu nhiên vào bảng 1.048.576 ngăn rồi đếm:

| Số nút trong ngăn | Có bao nhiêu ngăn như vậy |
| :---: | ---: |
| 0 | 512.617 |
| 1 | 367.394 |
| 2 | 130.653 |
| 3 | 31.385 |
| 4 | 5.619 |
| 5 | 793 |
| 6 | 101 |
| 7 | 14 |
| 8 trở lên | 0 |

![Phân bố thật: gần nửa số ngăn trống, hầu hết còn lại có 1 hoặc 2 nút, không ngăn nào tới 8](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/14-distribution.png)

Nút của cây tốn bộ nhớ khoảng gấp đôi nút thường, nên chỉ đáng đổi khi có chuyện bất thường. Ghi chú trong mã nguồn JDK tính xác suất một ngăn có đúng 8 nút là khoảng **6 phần 100 triệu**. Cây ở đó như bình chữa cháy: để phòng khi `hashCode` dở, hoặc khi kẻ xấu cố tình gửi lên các khóa trùng mã băm để làm nghẽn máy chủ.

---

## 5. Lớn lên

Quy tắc giống hệt [HashSet](./10-hash-set.md#4-hashset-lớn-lên-thế-nào), nhắc lại thật gọn:

- Bắt đầu với 16 ngăn, tạo khi có `put` đầu tiên.
- Số cặp vượt `số ngăn x 0,75` thì số ngăn **gấp đôi**.
- Mỗi nút hoặc ở lại ngăn cũ, hoặc sang ngăn `cũ + n`.
- Xóa bớt thì bảng **không** thu nhỏ lại.

![Vượt ngưỡng 12 thì bảng 16 ngăn thành 32 ngăn, mỗi nút chỉ có hai nơi để đi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/14-resize.png)

Nạp một lượng lớn dữ liệu đã biết trước số lượng thì dùng `HashMap.newHashMap(n)` để khỏi chia lại nhiều lần.

---

## 6. Tự viết một HashMap thu nhỏ

Viết được bản này là hiểu thật, không phải học thuộc:

```java
import java.util.Objects;

class MyHashMap<K, V> {
    private static class Node<K, V> {
        final int hash;
        final K key;
        V value;
        Node<K, V> next;

        Node(int hash, K key, V value) {
            this.hash = hash;
            this.key = key;
            this.value = value;
        }
    }

    private Node<K, V>[] table = newTable(4);           // để nhỏ cho dễ thấy
    private int size = 0;

    @SuppressWarnings("unchecked")
    private static <K, V> Node<K, V>[] newTable(int n) {
        return (Node<K, V>[]) new Node[n];
    }

    private static int hash(Object key) {
        int h = key == null ? 0 : key.hashCode();
        return h ^ (h >>> 16);
    }

    private Node<K, V> find(Object key) {               // get và containsKey dùng chung
        int h = hash(key);
        for (Node<K, V> n = table[h & (table.length - 1)]; n != null; n = n.next) {
            if (n.hash == h && Objects.equals(n.key, key)) {
                return n;
            }
        }
        return null;
    }

    V get(Object key) {
        Node<K, V> n = find(key);
        return n == null ? null : n.value;
    }

    V put(K key, V value) {
        Node<K, V> found = find(key);
        if (found != null) {                            // khóa đã có: ghi đè
            V old = found.value;
            found.value = value;
            return old;
        }
        append(table, new Node<>(hash(key), key, value));
        if (++size > table.length * 0.75) {
            resize();
        }
        return null;
    }

    private void append(Node<K, V>[] t, Node<K, V> node) {
        int i = node.hash & (t.length - 1);
        if (t[i] == null) {
            t[i] = node;
            return;
        }
        Node<K, V> last = t[i];
        while (last.next != null) {
            last = last.next;
        }
        last.next = node;                               // nối vào cuối ngăn
    }

    private void resize() {
        Node<K, V>[] bigger = newTable(table.length * 2);
        for (Node<K, V> n : table) {
            while (n != null) {
                Node<K, V> next = n.next;               // nhớ người sau trước khi gỡ ra
                n.next = null;
                append(bigger, n);
                n = next;
            }
        }
        table = bigger;
    }

    V remove(Object key) {
        int h = hash(key);
        int i = h & (table.length - 1);
        Node<K, V> prev = null;
        for (Node<K, V> n = table[i]; n != null; prev = n, n = n.next) {
            if (n.hash == h && Objects.equals(n.key, key)) {
                if (prev == null) {
                    table[i] = n.next;
                } else {
                    prev.next = n.next;
                }
                size--;
                return n.value;
            }
        }
        return null;
    }

    void print() {
        for (int i = 0; i < table.length; i++) {
            StringBuilder sb = new StringBuilder("  [" + i + "]");
            for (Node<K, V> n = table[i]; n != null; n = n.next) {
                sb.append(" ").append(n.key).append("=").append(n.value);
            }
            System.out.println(sb);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        MyHashMap<Integer, String> m = new MyHashMap<>();
        m.put(1, "An");
        m.put(5, "Binh");
        m.put(2, "Chi");
        m.print();
        System.out.println("put(5) returns " + m.put(5, "Bao") + ", put(9) returns " + m.put(9, "Dung"));
        m.print();
        System.out.println(m.get(9) + " " + m.get(7) + " " + m.remove(1) + " " + m.get(1));
    }
}
```

**Kết quả:**

```text
  [0]
  [1] 1=An 5=Binh
  [2] 2=Chi
  [3]
put(5) returns Binh, put(9) returns null
  [0]
  [1] 1=An 9=Dung
  [2] 2=Chi
  [3]
  [4]
  [5] 5=Bao
  [6]
  [7]
Dung null An null
```

Đọc kết quả: 1 và 5 chung ngăn 1. `put(5)` lần hai trả về `Binh` và không tăng `size`. `put(9)` là cặp thứ tư, vượt ngưỡng 3, bảng thành 8 ngăn, `5` tách ra ngăn riêng còn 1 và 9 vẫn chung ngăn.

**So với bản thật:** `HashMap` tạo bảng muộn hơn, chỉ đi qua ngăn một lần trong `put`, và biết hóa cây. Phần cốt lõi thì giống hệt.

---

## 7. Tốc độ

| Thao tác | Trung bình | Xấu nhất |
| :--- | :---: | :---: |
| `get`, `put`, `remove`, `containsKey` | `O(1)` | `O(log n)` khi ngăn là cây và khóa so sánh được, `O(n)` nếu không |
| `containsValue` | `O(n)` | `O(n)` |
| Duyệt hết | `O(số cặp + số ngăn)` | |

Đo với 1 triệu cặp trên máy của mình: `put` khoảng 200 tới 300 ms, `get` khoảng 70 ms. Tức là mỗi lần `get` chưa tới một phần mười triệu giây. Mỗi cặp tốn khoảng 41 byte, chưa tính khóa và giá trị.

Dòng cuối của bảng hay bị quên: duyệt phải đi qua **cả những ngăn trống**. Bảng từng chứa một triệu cặp rồi xóa gần hết thì duyệt vẫn chậm. Gặp trường hợp đó thì tạo `HashMap` mới từ cái cũ.

---

## 8. Dùng cho đúng

### 8.1. Đừng sửa khóa

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        List<String> route = new ArrayList<>(List.of("Hue", "Da Nang"));
        Map<List<String>, Integer> price = new HashMap<>();
        price.put(route, 120);

        route.add("Hoi An");                                      // sửa khóa đang nằm trong Map
        System.out.println(price.get(route));
        System.out.println(price.get(List.of("Hue", "Da Nang")));
        System.out.println(price);                                // vẫn ở đó, nhưng không ai tra ra
    }
}
```

**Kết quả:**

```text
null
null
{[Hue, Da Nang, Hoi An]=120}
```

![Khóa bị sửa thì mã băm đổi: tra bằng nội dung mới thì sai ngăn, tra bằng nội dung cũ thì equals không khớp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/14-mutated-key.png)

Cất bằng `List.copyOf(route)` thì an toàn.

### 8.2. Vì sao String là khóa tốt nhất?

- **Bất biến**, nên mã băm không bao giờ đổi.
- **Nhớ sẵn mã băm** sau lần tính đầu tiên, tra lại nhiều lần không tốn công.
- `equals` và `hashCode` đã viết đúng, dùng mọi ký tự nên trải khá đều.

`Integer`, `Long`, `enum`, `LocalDate` và `record` cũng tốt vì những lý do tương tự.

### 8.3. Đang duyệt thì đừng thêm, xóa khóa

`HashMap` đếm số lần sửa cấu trúc bằng `modCount`. Đang duyệt mà thấy số này thay đổi, nó ném `ConcurrentModificationException` thay vì âm thầm cho kết quả sai. Cách này gọi là **fail-fast**. Cách xóa đúng nằm ở [bài 13, mục 3.2](./13-map.md#32-sửa-và-xóa-khi-duyệt).

---

## 9. Nhiều luồng cùng dùng

### 9.1. HashMap làm mất dữ liệu

Hai luồng, mỗi luồng cộng 100.000 lần vào **cùng một khóa**. Đáp án đúng là 200.000. Kết quả bốn lần chạy thật với `HashMap`:

| Lần chạy | 1 | 2 | 3 | 4 |
| :--- | ---: | ---: | ---: | ---: |
| `HashMap` | 199.733 | 199.515 | 200.000 | 199.128 |
| `ConcurrentHashMap` | 200.000 | 200.000 | 200.000 | 200.000 |

![Hai luồng cùng đọc 5, cùng ghi 6, một lần cộng bị mất](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/14-lost-update.png)

"Cộng 1" thật ra là ba việc: đọc, cộng, ghi. Hai luồng cùng đọc được 5, cùng ghi 6, thế là mất một lần cộng. Lần chạy thứ ba lại **đúng**, và đó là lý do lỗi này rất khó tìm: nó chỉ xuất hiện thỉnh thoảng. Nó giống hệt *lost update* trong [transaction của SQL](../../database/sql/08-transactions.md).

Mất số đếm chưa phải tệ nhất. Hai luồng cùng làm bảng lớn lên có thể làm **mất cả cặp**. Ở Java 7 trở về trước, chuyện đó còn có thể tạo thành vòng lặp trong ngăn, khiến `get` chạy mãi không dừng.

### 9.2. ConcurrentHashMap

```java
import java.util.concurrent.ConcurrentHashMap;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        ConcurrentHashMap<String, Integer> hits = new ConcurrentHashMap<>();
        Runnable visitor = () -> {
            for (int i = 0; i < 100_000; i++) {
                hits.merge("home", 1, Integer::sum);      // cả ba việc gộp thành một
            }
        };
        Thread a = new Thread(visitor);
        Thread b = new Thread(visitor);
        a.start();
        b.start();
        a.join();
        b.join();
        System.out.println(hits);
    }
}
```

**Kết quả:**

```text
{home=200000}
```

`ConcurrentHashMap` không khóa cả bảng. Nó chỉ khóa **đúng ngăn đang ghi**, nên nhiều luồng ghi vào các ngăn khác nhau cùng lúc được, còn đọc thì hầu như không phải chờ ai.

> [!CAUTION]
> Đổi sang `ConcurrentHashMap` mà vẫn viết `map.put(k, map.get(k) + 1)` thì **vẫn mất dữ liệu**, vì giữa `get` và `put` luồng khác có thể chen vào. Phải dùng một phương thức làm trọn gói: `merge`, `compute`, `putIfAbsent`. Xem đầy đủ ở [bài 8 phần Đa luồng](../multithreading/08-concurrent-utilities.md).

### 9.3. HashMap, Hashtable, ConcurrentHashMap

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Câu hỏi phỏng vấn quen thuộc:

| | `HashMap` | `Hashtable` | `ConcurrentHashMap` |
| :--- | :--- | :--- | :--- |
| Nhiều luồng | Không an toàn | An toàn | An toàn |
| Cách khóa | Không khóa | Khóa **cả bảng**, mỗi lúc một luồng | Khóa từng ngăn khi ghi |
| `null` | Khóa và giá trị đều được | Không | Không |
| Duyệt khi bị sửa | Ném `ConcurrentModificationException` | Ném | Không ném |
| Có từ | Java 1.2 | Java 1.0 | Java 5 |
| Nên dùng | Mặc định | Không, đã lỗi thời | Khi nhiều luồng |

Vì sao `ConcurrentHashMap` cấm `null`? Vì `get` ra `null` thì không biết là "không có" hay "có mà rỗng". Với một luồng, ta hỏi thêm `containsKey`. Với nhiều luồng, giữa hai câu hỏi dữ liệu có thể đã đổi, nên câu trả lời thành vô nghĩa.

---

## 10. Bài toán

### 10.1. Có bao nhiêu đoạn liên tiếp có tổng bằng k?

**Đề:** trong `[3, 4, 7, 2, -3, 1, 4, 2]`, đếm số đoạn liên tiếp có tổng bằng 7.

**Ý tưởng: tổng cộng dồn.** Gọi `sum` là tổng từ đầu tới vị trí hiện tại. Đoạn từ sau vị trí `j` tới đây có tổng `k` khi `sum - tổng tại j = k`, tức là **trước đây đã từng có tổng cộng dồn bằng `sum - k`**. Vậy cứ đi tới đâu, ghi lại tổng cộng dồn tới đó, và hỏi `Map`: "`sum - k` đã xuất hiện mấy lần?".

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    static int countSubarrays(int[] a, int k) {
        Map<Integer, Integer> seen = new HashMap<>();      // tổng cộng dồn -> số lần đã gặp
        seen.put(0, 1);                                    // chưa đi phần tử nào thì tổng là 0
        int sum = 0;
        int count = 0;
        for (int x : a) {
            sum += x;
            count += seen.getOrDefault(sum - k, 0);        // hỏi trước
            seen.merge(sum, 1, Integer::sum);              // ghi sau
        }
        return count;
    }

    public static void main(String[] args) {
        System.out.println(countSubarrays(new int[]{3, 4, 7, 2, -3, 1, 4, 2}, 7));
        System.out.println(countSubarrays(new int[]{1, 1, 1}, 2));
    }
}
```

**Kết quả:**

```text
4
2
```

![Tổng cộng dồn 0, 3, 7, 14, 16, 13, 14, 18, 20: ở mỗi vị trí hỏi xem tổng trừ 7 đã gặp mấy lần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/14-prefix-sum.png)

Bốn đoạn đó là `[3, 4]`, `[7]`, `[7, 2, -3, 1]` và `[1, 4, 2]`. Thử mọi đoạn thì `O(n²)`, cách này `O(n)`. Dòng `seen.put(0, 1)` là chỗ hay quên nhất: thiếu nó thì mất những đoạn bắt đầu từ phần tử đầu tiên.

### 10.2. Nhớ lại kết quả đã tính

**Đề:** cầu thang có `n` bậc, mỗi bước đi 1 hoặc 2 bậc. Có bao nhiêu cách đi?

Số cách tới bậc `n` bằng số cách tới bậc `n - 1` cộng số cách tới bậc `n - 2`. Viết đệ quy thẳng thì cùng một bậc bị tính đi tính lại hàng tỉ lần. Cất kết quả vào `Map` là xong:

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    static long calls = 0;
    static final Map<Integer, Long> memo = new HashMap<>();

    static long plain(int n) {
        calls++;
        return n <= 1 ? 1 : plain(n - 1) + plain(n - 2);
    }

    static long remembered(int n) {
        calls++;
        if (n <= 1) {
            return 1;
        }
        Long known = memo.get(n);
        if (known != null) {
            return known;
        }
        long result = remembered(n - 1) + remembered(n - 2);
        memo.put(n, result);
        return result;
    }

    public static void main(String[] args) {
        System.out.println(plain(35) + " ways, " + calls + " calls");
        calls = 0;
        System.out.println(remembered(35) + " ways, " + calls + " calls");
        System.out.println(remembered(80) + " ways");
    }
}
```

**Kết quả:**

```text
14930352 ways, 29860703 calls
14930352 ways, 69 calls
37889062373143906 ways
```

![Không nhớ thì gần 30 triệu lần gọi, có Map nhớ kết quả thì 69 lần gọi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/14-memo.png)

> [!WARNING]
> Nhiều người viết gọn thành `memo.computeIfAbsent(n, k -> remembered(k - 1) + remembered(k - 2))`. Với `HashMap` thì **sai**: hàm bên trong lại sửa chính `Map` đang tính, và Java 9 trở lên ném `ConcurrentModificationException`. Xem [câu đố 12.2](#122-tính-lồng-trong-computeifabsent).

### 10.3. Hai chuỗi cùng khuôn

**Đề:** `"egg"` và `"add"` cùng khuôn, vì thay `e` bằng `a`, `g` bằng `d` là được. `"foo"` và `"bar"` thì không. Mỗi chữ chỉ được thay bằng **một** chữ, và hai chữ khác nhau không được thay bằng cùng một chữ.

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    static boolean samePattern(String a, String b) {
        if (a.length() != b.length()) {
            return false;
        }
        Map<Character, Character> forward = new HashMap<>();
        Map<Character, Character> backward = new HashMap<>();
        for (int i = 0; i < a.length(); i++) {
            char x = a.charAt(i);
            char y = b.charAt(i);
            Character y0 = forward.putIfAbsent(x, y);        // null: x chưa có cặp
            Character x0 = backward.putIfAbsent(y, x);
            if ((y0 != null && y0 != y) || (x0 != null && x0 != x)) {
                return false;
            }
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println(samePattern("egg", "add") + " " + samePattern("foo", "bar")
                + " " + samePattern("ab", "cc"));
    }
}
```

**Kết quả:**

```text
true false false
```

Cặp cuối cho thấy vì sao cần **hai** `Map`: `a` thành `c`, `b` thành `c`. Chỉ nhìn chiều xuôi thì không phát hiện ra.

---

## 11. Những câu hỏi đào sâu

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 11.1. Vì sao số ngăn là lũy thừa của 2?

Để tính số ngăn bằng `&` thay cho phép chia, và để khi gấp đôi mỗi nút chỉ có hai nơi để đi. Cái giá là phải trộn bit. Xem [bài 10, mục 10.1](./10-hash-set.md#101-vì-sao-số-ngăn-luôn-là-lũy-thừa-của-2).

### 11.2. Java 7 và Java 8 khác nhau gì?

| | Java 7 | Java 8 trở đi |
| :--- | :--- | :--- |
| Ngăn đông | Luôn là danh sách | Danh sách, rồi cây |
| Xấu nhất | `O(n)` | `O(log n)` với khóa so sánh được |
| Nối nút mới | Vào **đầu** ngăn | Vào **cuối** ngăn |
| Chia lại | Đảo ngược thứ tự trong ngăn | Giữ nguyên thứ tự |

### 11.3. equals giống mà hashCode khác thì sao?

Hai khóa vào hai ngăn khác nhau, nên `HashMap` không bao giờ so chúng với nhau. Kết quả là có hai cặp "trùng khóa", và `get` không thấy thứ vừa `put`. Ví dụ chạy thật ở [bài 8, mục 4.4](./08-equals-and-hash-code.md#44-quên-hashcode-thì-sao).

### 11.4. Hai lớp đặc biệt

- **`IdentityHashMap`** so khóa bằng `==` thay cho `equals`. Dùng khi cần phân biệt từng đối tượng, ví dụ khi sao chép một mạng đối tượng.
- **`WeakHashMap`** để bộ dọn rác lấy đi những cặp mà khóa không còn ai khác dùng. Dùng để gắn thêm dữ liệu cho đối tượng mà không giữ nó sống mãi.

---

## 12. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 12.1. Ba khóa hay một khóa?

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<Object, String> m = new HashMap<>();
        m.put(1, "int");
        m.put(1L, "long");
        m.put('1', "char");
        m.put("1", "string");
        m.put(1, "again");
        System.out.println(m.size() + " " + m.get(1));
    }
}
```

**Kết quả:**

```text
4 again
```

`Integer`, `Long`, `Character` và `String` không bao giờ `equals` nhau, dù trông giống nhau. Chỉ `put(1, ...)` lần hai mới trùng.

### 12.2. Tính lồng trong computeIfAbsent

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    static final Map<Integer, Long> memo = new HashMap<>();

    static long fib(int n) {
        if (n <= 1) {
            return n;
        }
        return memo.computeIfAbsent(n, k -> fib(k - 1) + fib(k - 2));
    }

    public static void main(String[] args) {
        try {
            System.out.println(fib(10));
        } catch (java.util.ConcurrentModificationException e) {
            System.out.println("ConcurrentModificationException");
        }
    }
}
```

**Kết quả:**

```text
ConcurrentModificationException
```

Chỉ có một luồng mà vẫn bị. `computeIfAbsent` đang làm dở thì hàm bên trong đã thêm khóa khác vào cùng `Map`. Hãy tách ra `get` rồi `put`, như ở [mục 10.2](#102-nhớ-lại-kết-quả-đã-tính).

### 12.3. Khóa null nằm đâu?

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> m = new HashMap<>();
        m.put("b", 2);
        m.put("a", 1);
        m.put(null, 0);
        System.out.println(m);
        System.out.println(m.merge("a", 5, (x, y) -> null) + " " + m.keySet());
    }
}
```

**Kết quả:**

```text
{null=0, a=1, b=2}
null [null, b]
```

`null` có mã băm 0 nên nằm ở ngăn 0, đứng đầu khi duyệt. `merge` gộp ra `null` thì khóa bị xóa.

---

## 13. Ví dụ tổng hợp: phần mềm bãi giữ xe

**Yêu cầu:**

- Xe vào: ghi biển số và giờ vào. Biển số đang ở trong bãi thì từ chối.
- Xe ra: tra theo biển số, tính tiền theo loại xe và số giờ, giờ lẻ tính tròn lên.
- Biết trong bãi đang có bao nhiêu xe mỗi loại.
- Cuối ngày: doanh thu theo loại xe, và khách nào gửi nhiều lần nhất.

```java
import java.util.EnumMap;
import java.util.HashMap;
import java.util.Map;

enum Kind {
    BIKE(3), CAR(20);

    final int pricePerHour;                       // nghìn đồng

    Kind(int pricePerHour) {
        this.pricePerHour = pricePerHour;
    }
}

record Ticket(String plate, Kind kind, int minuteIn) { }

class ParkingLot {
    private final Map<String, Ticket> inside = new HashMap<>();              // bảng tra: biển số -> vé
    private final Map<Kind, Integer> occupied = new EnumMap<>(Kind.class);
    private final Map<Kind, Integer> revenue = new EnumMap<>(Kind.class);
    private final Map<String, Integer> visits = new HashMap<>();

    private static String normalize(String plate) {                          // "59-x1 23456" và "59X123456" là một
        return plate.replaceAll("[^A-Za-z0-9]", "").toUpperCase();
    }

    boolean enter(String plate, Kind kind, int minute) {
        String key = normalize(plate);
        if (inside.putIfAbsent(key, new Ticket(key, kind, minute)) != null) {
            System.out.println(key + " is already inside");
            return false;
        }
        occupied.merge(kind, 1, Integer::sum);
        visits.merge(key, 1, Integer::sum);
        return true;
    }

    int leave(String plate, int minute) {
        Ticket t = inside.remove(normalize(plate));                          // vừa tra vừa xóa
        if (t == null) {
            System.out.println(plate + " not found");
            return 0;
        }
        int hours = Math.max(1, (minute - t.minuteIn() + 59) / 60);          // làm tròn lên
        int fee = hours * t.kind().pricePerHour;
        occupied.merge(t.kind(), -1, Integer::sum);
        revenue.merge(t.kind(), fee, Integer::sum);
        System.out.println(t.plate() + " pays " + fee + "k for " + hours + "h");
        return fee;
    }

    void print() {
        System.out.println("inside " + occupied + ", revenue " + revenue);
        String best = null;
        for (var e : visits.entrySet()) {
            if (best == null || e.getValue() > visits.get(best)) {
                best = e.getKey();
            }
        }
        System.out.println("most visits: " + best + " x" + visits.get(best));
    }
}

public class Main {
    public static void main(String[] args) {
        ParkingLot lot = new ParkingLot();
        lot.enter("59-X1 234.56", Kind.BIKE, 0);
        lot.enter("51A-888.88", Kind.CAR, 10);
        lot.enter("59x1 23456", Kind.BIKE, 15);          // cùng một chiếc, gõ khác kiểu
        lot.leave("59-X1 234.56", 125);
        lot.enter("59-X1 234.56", Kind.BIKE, 300);
        lot.leave("51A-888.88", 70);
        lot.leave("60-B1 000.00", 80);
        lot.print();
    }
}
```

**Kết quả:**

```text
59X123456 is already inside
59X123456 pays 9k for 3h
51A88888 pays 20k for 1h
60-B1 000.00 not found
inside {BIKE=1, CAR=0}, revenue {BIKE=9, CAR=20}
most visits: 59X123456 x2
```

![Biển số được chuẩn hóa thành khóa, inside giữ vé của xe trong bãi, các Map khác đếm và cộng tiền](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/14-parking.png)

**Nhìn lại:**

- **Chuẩn hóa khóa** trước khi cất và trước khi tra. Người dùng gõ `59x1 23456` hay `59-X1 234.56` thì cũng phải ra một chiếc xe. Quên bước này là lỗi phổ biến nhất khi dùng `String` làm khóa.
- `putIfAbsent` vừa kiểm tra vừa thêm, không cần `containsKey` rồi `put`.
- `remove` trả về giá trị vừa xóa, nên "tra rồi xóa" chỉ là một câu lệnh.
- Khóa là `enum` thì dùng `EnumMap`, in ra lại đúng thứ tự khai báo.

**Tự thử thêm:** giới hạn 100 chỗ cho xe máy, 20 chỗ cho ô tô. Và cho tra "xe này đang ở hàng nào".

---

## 14. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Lớp làm khóa quên `hashCode` hoặc `equals` | `put` xong `get` ra `null` |
| 2 | `hashCode` trả về hằng số, hoặc chỉ dùng thuộc tính ít giá trị | Đúng nhưng chậm, tới hàng nghìn lần |
| 3 | Sửa khóa đang nằm trong `Map` | Không tra, không xóa được |
| 4 | Không chuẩn hóa khóa `String` (hoa thường, dấu cách) | Một thứ thành nhiều khóa |
| 5 | Dùng chung `HashMap` giữa nhiều luồng | Mất dữ liệu, lúc có lúc không |
| 6 | `ConcurrentHashMap` mà vẫn `put(k, get(k) + 1)` | Vẫn mất. Dùng `merge` |
| 7 | Gọi đệ quy sửa chính `Map` trong `computeIfAbsent` | `ConcurrentModificationException` |
| 8 | Tưởng `new HashMap<>(1000)` chứa 1.000 cặp không phải chia lại | Dùng `HashMap.newHashMap(1000)` |
| 9 | Dùng `Hashtable` cho code mới | Khóa cả bảng, chậm. Dùng `ConcurrentHashMap` |
| 10 | Dùng `HashMap` làm bộ nhớ đệm mà không giới hạn | Chỉ thêm không bớt, cuối cùng hết bộ nhớ. Xem [bài 15](./15-linked-hash-map.md) |

---

## 15. Tóm tắt nhanh

> [!NOTE]
> - `HashMap` là **mảng các ngăn**, mỗi ngăn chứa các nút gồm mã băm, khóa, giá trị, nút kế tiếp.
> - `put`: tính băm, tìm ngăn, trống thì đặt, trùng khóa thì **ghi đè giá trị**, không trùng thì nối cuối, quá 75% thì gấp đôi.
> - `get`: tính băm, tìm ngăn, so **mã băm trước**, `equals` sau.
> - Ngăn hơn 8 nút **và** bảng từ 64 ngăn thì thành **cây đỏ đen**. Với `hashCode` tốt thì gần như không xảy ra.
> - `hashCode` dở không gây lỗi, chỉ làm chậm. Nguy hiểm vì không ai báo.
> - Khóa phải bất biến. `String` là khóa lý tưởng vì nhớ sẵn mã băm.
> - Nhiều luồng thì dùng `ConcurrentHashMap` cùng `merge`, `compute`.
> - Trung bình `O(1)`, không có thứ tự.

---

## 16. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 16.1. Dễ: Đoán kết quả: khóa nào còn?

```java
import java.util.HashMap;
import java.util.Map;

record Seat(int row, int number) {
}

public class Main {
    public static void main(String[] args) {
        Map<Seat, String> seats = new HashMap<>();
        seats.put(new Seat(1, 5), "An");
        seats.put(new Seat(5, 1), "Binh");
        seats.put(new Seat(1, 5), "Chi");

        System.out.println(seats.size());
        System.out.println(seats.get(new Seat(1, 5)));
        System.out.println(seats.get(new Seat(2, 2)));
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`record` có sẵn `equals` và `hashCode` theo nội dung. Ghế (1, 5) và ghế (5, 1) có phải một không?

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
2
Chi
null
```

Hai lần dùng `new Seat(1, 5)` là hai đối tượng khác nhau, nhưng là **một khóa**, nên Chi ghi đè An. Đổi `record` thành lớp thường không có `equals` và `hashCode` thì kết quả sẽ là 3, `null`, `null`.

</details>

### 16.2. Vừa: Hai từ có phải đảo chữ của nhau không?

Hai từ gọi là **đảo chữ** của nhau nếu dùng đúng các chữ cái đó. Viết `isAnagram(a, b)` bằng một `HashMap` đếm chữ, không sắp xếp chuỗi.

**Kết quả cần in ra** cho (`listen`, `silent`), (`hello`, `helol`), (`aab`, `abb`):

```text
true
true
false
```

<details>
<summary><b>Gợi ý</b></summary>

Đếm từng chữ của `a` (cộng 1). Rồi đi qua `b`, trừ 1. Trừ mà ra số âm nghĩa là `b` dùng nhiều hơn số chữ `a` có. So độ dài trước để loại nhanh.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    static boolean isAnagram(String a, String b) {
        if (a.length() != b.length()) {
            return false;
        }
        Map<Character, Integer> counts = new HashMap<>();
        for (char ch : a.toCharArray()) {
            counts.merge(ch, 1, Integer::sum);
        }
        for (char ch : b.toCharArray()) {
            if (counts.merge(ch, -1, Integer::sum) < 0) {
                return false;
            }
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println(isAnagram("listen", "silent"));
        System.out.println(isAnagram("hello", "helol"));
        System.out.println(isAnagram("aab", "abb"));
    }
}
```

Vì sao đi hết `b` mà không có số âm thì chắc chắn đúng? Vì hai chuỗi **dài bằng nhau**. Không thiếu chữ nào thì cũng không thể thừa chữ nào. Bỏ dòng so độ dài là sai với `("aab", "ab")`.

</details>

### 16.3. Khó: Ghép cặp bài hát

Mỗi bài hát dài một số giây. Đếm số cặp bài có **tổng thời gian chia hết cho 60**, để ghép vừa các quãng quảng cáo tròn phút. Phải chạy trong `O(n)`.

**Kết quả cần in ra** cho `{30, 20, 150, 100, 40}` và `{60, 60, 60}`:

```text
3
3
```

<details>
<summary><b>Gợi ý</b></summary>

Chỉ phần dư khi chia cho 60 là quan trọng. Bài có dư 20 cần ghép với bài có dư 40. Bài có dư 0 cần ghép với dư 0, nên dùng `(60 - dư) % 60`. Đếm số bài đã đi qua theo từng phần dư.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    static int pairs(int[] seconds) {
        Map<Integer, Integer> seen = new HashMap<>();
        int result = 0;
        for (int s : seconds) {
            int rest = s % 60;
            int need = (60 - rest) % 60;
            result += seen.getOrDefault(need, 0);     // ghép với các bài đã đi qua
            seen.merge(rest, 1, Integer::sum);
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println(pairs(new int[] {30, 20, 150, 100, 40}));
        System.out.println(pairs(new int[] {60, 60, 60}));
    }
}
```

Thứ tự hai dòng cuối trong vòng lặp rất quan trọng: **hỏi trước, ghi sau**. Ghi trước thì một bài dài 60 giây sẽ tự ghép với chính nó. Mẫu "đi qua và nhớ những gì đã gặp" này giải được rất nhiều bài đếm cặp.

</details>

---

## 17. Câu hỏi ôn tập

### Bên trong

<details>
<summary><b>Câu 1:</b> Bên trong <code>HashMap</code> là cấu trúc gì?</summary>

Một mảng các ngăn. Mỗi ngăn trống, hoặc chứa một danh sách nối các nút, hoặc một cây đỏ đen.

</details>

<details>
<summary><b>Câu 2:</b> Mỗi nút giữ những gì?</summary>

Mã băm, khóa, giá trị, và tham chiếu tới nút kế tiếp trong ngăn.

</details>

<details>
<summary><b>Câu 3:</b> Từ khóa tới số ngăn qua những bước nào?</summary>

Gọi `hashCode()`, trộn bit `h ^ (h >>> 16)`, rồi lấy `h & (n - 1)`.

</details>

<details>
<summary><b>Câu 4:</b> Khóa <code>null</code> nằm ở ngăn nào?</summary>

Ngăn 0, vì mã băm của `null` được quy ước là 0. Vì vậy `HashMap` cho đúng một khóa `null`. `TreeMap` và `ConcurrentHashMap` thì không cho.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao nút nhớ sẵn mã băm?</summary>

Để so nhanh trước khi gọi `equals`, và để chia lại ngăn mà không phải tính lại.

</details>

### put và get

<details>
<summary><b>Câu 6:</b> Kể các bước của <code>put</code>.</summary>

Tính mã băm, tìm ngăn, ngăn trống thì đặt vào, gặp khóa bằng nhau thì ghi đè giá trị, không gặp thì nối vào cuối, cuối cùng kiểm tra ngưỡng để tăng gấp đôi.

</details>

<details>
<summary><b>Câu 7:</b> <code>put</code> với khóa đã có thì thay gì, giữ gì?</summary>

Thay giá trị, giữ nguyên đối tượng khóa cũ. Thường không thấy khác biệt, vì hai khóa bằng nhau. Chỉ lộ ra khi chúng bằng nhau mà trông khác nhau.

</details>

<details>
<summary><b>Câu 8:</b> Trong ngăn, <code>get</code> so khóa theo thứ tự nào?</summary>

So mã băm trước, khớp rồi mới gọi `equals`. So hai số thì gần như không tốn gì, còn `equals` của một chuỗi dài phải đi qua từng ký tự.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao vẫn cần <code>equals</code> khi đã có mã băm?</summary>

Vì hai khóa khác nhau có thể trùng mã băm. `equals` mới quyết định có đúng là khóa đó không.

</details>

<details>
<summary><b>Câu 10:</b> <code>put</code> trả về <code>null</code> có chắc là khóa mới không?</summary>

Không chắc. Có thể khóa đã có nhưng giá trị cũ là `null`. Muốn chắc thì hỏi `containsKey` trước, hoặc đừng cất giá trị `null`.

</details>

### Băm và cây

<details>
<summary><b>Câu 11:</b> <code>hashCode</code> luôn trả về 7 thì <code>HashMap</code> có chạy sai không?</summary>

Không sai, nhưng mọi khóa dồn vào một ngăn nên rất chậm. `equals` vẫn phân biệt được từng khóa. Đo thử là thấy ngay: tìm từ trung bình `O(1)` tụt xuống như tìm trong một danh sách dài.

</details>

<details>
<summary><b>Câu 12:</b> Khi nào một ngăn được đổi thành cây?</summary>

Khi ngăn có hơn 8 nút và bảng có ít nhất 64 ngăn. Chuyện này rất hiếm với `hashCode` viết tốt. Nó là lưới đỡ cho trường hợp xấu, không phải cách hoạt động thường ngày.

</details>

<details>
<summary><b>Câu 13:</b> Ngăn quá 8 nút nhưng bảng chưa đủ 64 ngăn thì sao?</summary>

Bảng tăng gấp đôi số ngăn thay vì hóa cây. Bảng còn nhỏ thì đông có thể chỉ vì thiếu ngăn, chia thêm ngăn là giãn ra.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao chọn con số 8?</summary>

Với `hashCode` tốt, xác suất một ngăn có 8 nút cực nhỏ. Nút cây tốn bộ nhớ hơn nên chỉ đổi khi có chuyện bất thường.

</details>

<details>
<summary><b>Câu 15:</b> Khi nào cây được đổi về danh sách?</summary>

Khi chia lại ngăn mà nhánh cây còn từ 6 nút trở xuống. Lúc xóa mà cây còn quá nhỏ thì cũng đổi về.

</details>

<details>
<summary><b>Câu 16:</b> Khóa nên là <code>Comparable</code> có lợi gì cho <code>HashMap</code>?</summary>

Khi ngăn hóa cây và nhiều khóa trùng mã băm, `compareTo` giúp tìm trong cây mà không phải dò cả hai nhánh.

</details>

### Lớn lên và tốc độ

<details>
<summary><b>Câu 17:</b> Mặc định, <code>HashMap</code> tăng số ngăn khi nào?</summary>

Khi số cặp vượt 75% số ngăn. Với 16 ngăn là khi thêm cặp thứ 13.

</details>

<details>
<summary><b>Câu 18:</b> Khi tăng gấp đôi, một nút có thể chuyển tới đâu?</summary>

Ở lại ngăn cũ, hoặc sang ngăn cũ cộng với số ngăn trước đó. Vì số ngăn gấp đôi nghĩa là nhìn thêm đúng một bit của mã băm: bit đó là 0 thì ở lại, là 1 thì chuyển đi.

</details>

<details>
<summary><b>Câu 19:</b> Tốc độ trung bình và xấu nhất của <code>get</code>?</summary>

Trung bình `O(1)`. Xấu nhất `O(log n)` khi ngăn là cây và khóa so sánh được.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao duyệt một <code>HashMap</code> gần rỗng vẫn có thể chậm?</summary>

Vì phải đi qua cả những ngăn trống, mà bảng không tự thu nhỏ khi xóa.

</details>

<details>
<summary><b>Câu 21:</b> Biết trước khoảng 1.000 cặp thì tạo <code>HashMap</code> thế nào?</summary>

`HashMap.newHashMap(1000)` từ Java 19. `new HashMap<>(1000)` thì không đủ: bảng có 1.024 ngăn, tới cặp thứ 769 là phải tăng. Java cũ hơn thì viết `new HashMap<>(1334)`.

</details>

### Dùng cho đúng

<details>
<summary><b>Câu 22:</b> Vì sao <code>String</code> là khóa tốt?</summary>

Bất biến, nhớ sẵn mã băm, `equals` và `hashCode` viết đúng. Tương tự là `Integer`, `Long`, `enum`, `LocalDate` và `record` chỉ chứa những kiểu đó.

</details>

<details>
<summary><b>Câu 23:</b> Sửa nội dung khóa sau khi <code>put</code> thì sao?</summary>

Mã băm đổi, không tra và không xóa được cặp đó nữa, dù nó vẫn nằm trong `Map`.

</details>

<details>
<summary><b>Câu 24:</b> <code>ConcurrentModificationException</code> có phải chỉ xảy ra khi có nhiều luồng không?</summary>

Không. Một luồng vừa duyệt vừa thêm hoặc xóa khóa cũng bị. Cách sửa khi chỉ có một luồng: `entrySet().removeIf(...)`, hoặc gom các khóa cần xóa ra danh sách rồi xóa sau.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao không nên viết đệ quy có nhớ bằng <code>computeIfAbsent</code> trên <code>HashMap</code>?</summary>

Vì hàm bên trong sửa chính `Map` đang tính, gây `ConcurrentModificationException`.

</details>

### Nhiều luồng

<details>
<summary><b>Câu 26:</b> Hai luồng cùng cộng vào một khóa của <code>HashMap</code> thì vì sao mất số?</summary>

Vì đọc, cộng, ghi là ba việc rời nhau. Hai luồng có thể cùng đọc một giá trị rồi ghi đè kết quả của nhau.

</details>

<details>
<summary><b>Câu 27:</b> <code>ConcurrentHashMap</code> nhanh hơn <code>Hashtable</code> nhờ đâu?</summary>

Nó chỉ khóa ngăn đang ghi, còn `Hashtable` khóa cả bảng cho mỗi thao tác.

</details>

<details>
<summary><b>Câu 28:</b> <code>concurrentMap.put(k, concurrentMap.get(k) + 1)</code> có an toàn không?</summary>

Không, vì luồng khác có thể chen vào giữa `get` và `put`. Dùng `merge`.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao <code>ConcurrentHashMap</code> không cho giá trị <code>null</code>?</summary>

Vì không phân biệt được không có khóa với giá trị `null`, và hỏi thêm `containsKey` thì dữ liệu có thể đã đổi.

</details>

<details>
<summary><b>Câu 30:</b> Đếm số đoạn liên tiếp có tổng <code>k</code> bằng <code>HashMap</code> thì khóa và giá trị là gì?</summary>

Khóa là tổng cộng dồn, giá trị là số lần tổng đó đã xuất hiện. Nhớ đặt sẵn tổng 0 xuất hiện 1 lần.

</details>

---

| [« Bài 13: Bảng tra cứu (Map)](./13-map.md) | [Về đầu trang](#bài-14-bảng-tra-cứu-băm-hashmap) | [Bài 15: Bảng tra cứu giữ thứ tự (LinkedHashMap) »](./15-linked-hash-map.md) |
| :--- | :---: | ---: |
