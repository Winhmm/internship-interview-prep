# Bài 13: Bảng tra cứu (Map)

> **Java Core · Collections · Bài 13/17**
>
> Tên ra số điện thoại, mã sản phẩm ra giá, từ ra số lần xuất hiện. Cứ khi nào có câu hỏi dạng "**cái này ứng với cái gì?**" là bạn cần `Map`. Đây là collection được dùng nhiều nhất cùng với `List`, và là lời giải của rất nhiều bài phỏng vấn. Bài này dạy cách **dùng** cho thành thạo. Ba bài sau sẽ mở từng loại `Map` ra xem bên trong.

**Sau bài này bạn sẽ nắm được:**

- [x] Khóa, giá trị, cặp: ba từ phải phân biệt được
- [x] `put`, `get` và ý nghĩa của giá trị trả về
- [x] Ba cách duyệt, và cách xóa khi duyệt
- [x] `merge`, `computeIfAbsent`: viết một dòng thay cho năm dòng
- [x] Ba mẫu dùng mãi: đếm, gom nhóm, lập bảng tra
- [x] Sắp xếp `Map` theo giá trị
- [x] Chọn khóa cho đúng, và chọn loại `Map` phù hợp

**Bản đồ bài học:**

```mermaid
mindmap
  root((Map))
    Khái niệm
      Khóa không trùng
      Giá trị được trùng
      Một cặp là Entry
    Thao tác
      put và get
      getOrDefault
      merge
      computeIfAbsent
    Duyệt
      entrySet
      keySet
      values
    Mẫu hay dùng
      Đếm
      Gom nhóm
      Bảng tra
    Các loại
      HashMap
      LinkedHashMap
      TreeMap
      EnumMap
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Trước khi viết code, luôn nói thành câu: "khóa là gì, giá trị là gì?". Nói được câu đó thì code gần như tự viết ra.
> 2. Khi dạy, phát cho mỗi học sinh một mẩu giấy, đọc to một câu dài và nhờ cả lớp đếm chữ cái. Cả lớp sẽ tự kẻ bảng hai cột. Đó chính là `Map`.
> 3. [Mục 4](#4-những-phương-thức-viết-một-dòng) và [mục 5](#5-ba-mẫu-dùng-mãi) là phần dùng hằng ngày, nên gõ lại từng ví dụ.

> [!NOTE]
> **Kiến thức cần có trước:** [Set](./09-set.md) và [equals, hashCode](./08-equals-and-hash-code.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Map là gì?](#1-map-là-gì)
2. [Các thao tác cơ bản](#2-các-thao-tác-cơ-bản)
3. [Duyệt Map](#3-duyệt-map)
4. [Những phương thức viết một dòng](#4-những-phương-thức-viết-một-dòng)
5. [Ba mẫu dùng mãi](#5-ba-mẫu-dùng-mãi)
6. [Sắp xếp Map theo giá trị](#6-sắp-xếp-map-theo-giá-trị)
7. [Chọn gì làm khóa?](#7-chọn-gì-làm-khóa)
8. [Map không sửa được](#8-map-không-sửa-được)
9. [Chọn loại Map nào?](#9-chọn-loại-map-nào)
10. [Bài toán](#10-bài-toán)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Ví dụ tổng hợp: báo cáo cuối ngày của quán trà sữa](#12-ví-dụ-tổng-hợp-báo-cáo-cuối-ngày-của-quán-trà-sữa)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Trước cửa siêu thị có dãy tủ gửi đồ. Bạn bỏ ba lô vào, khóa lại và cầm theo **chìa số 7**.

- Lúc ra, bạn không đi mở từng tủ để tìm ba lô. Bạn đưa chìa số 7, tới thẳng tủ số 7.
- Không có hai chìa cùng số 7. Nhưng hai tủ khác nhau **có thể đựng hai chiếc ba lô y hệt nhau**.
- Từ chìa ra đồ thì dễ. Còn hỏi ngược lại "chiếc ba lô đỏ ở tủ nào?" thì phải mở từng tủ.
- Bỏ đồ mới vào tủ số 7 thì đồ cũ phải lấy ra.

Tiếng Anh gọi chìa khóa là *key*, và `Map` cũng gọi nó là **key**. Bốn gạch đầu dòng trên là bốn tính chất quan trọng nhất của `Map`, bạn vừa học xong mà chưa thấy dòng code nào.

![Tủ gửi đồ: chìa số 7 mở đúng tủ số 7, hai tủ khác nhau có thể đựng đồ giống nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/13-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Khóa (key)** | Thứ dùng để tra, không được trùng | Chìa khóa tủ |
| **Giá trị (value)** | Thứ tìm thấy, được trùng | Đồ trong tủ |
| **Cặp (entry)** | Một khóa đi cùng một giá trị | Một ngăn tủ |
| **Ghi đè** | `put` vào khóa đã có thì giá trị cũ bị thay | Bỏ đồ mới, lấy đồ cũ ra |
| **Tần suất** | Số lần xuất hiện | Kẻ vạch đếm phiếu bầu |
| **Gom nhóm** | Chia phần tử vào các rổ theo một tiêu chí | Phân loại rác |
| **Bảng tra (index)** | `Map` từ mã ra đối tượng | Danh bạ, mục lục sách |
| **Khóa ghép** | Khóa gồm nhiều thông tin | "Phòng 12, tầng 3" |
| **Khung nhìn** | Nhìn vào dữ liệu gốc, không phải bản sao | Cửa sổ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4.1, 4.2, 5.1, 5.2, 9 | Dùng được `Map` cho việc hằng ngày |
| **Lần hai** | 4.3, 4.4, 5.3, 6, 7, 10, 12 | Viết gọn, sắp xếp được, giải bài toán |
| **Khi ôn phỏng vấn** | 8, 11 | Trả lời câu hỏi chi tiết và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Map là gì?

### 1.1. Khóa, giá trị, cặp

`Map<K, V>` là một tập hợp các **cặp**. Mỗi cặp gồm một **khóa** kiểu `K` và một **giá trị** kiểu `V`:

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> prices = new HashMap<>();
        prices.put("latte", 45);
        prices.put("mocha", 50);
        prices.put("milk tea", 45);         // giá trị được phép trùng

        System.out.println(prices.get("latte"));
        System.out.println(prices.size() + " drinks");
    }
}
```

**Kết quả:**

```text
45
3 drinks
```

![Một Map: cột khóa không trùng, cột giá trị được trùng, mỗi dòng là một cặp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/13-anatomy.png)

| | Khóa | Giá trị |
| :--- | :--- | :--- |
| Trùng | Không | Được |
| Dùng để | Tra cứu, rất nhanh | Là kết quả |
| Kiểu dữ liệu | Có `equals`, `hashCode` đúng, và nên bất biến | Kiểu nào cũng được, kể cả `List` hay một `Map` khác |

Kiểu nguyên thủy không dùng trực tiếp được, nên viết `Map<String, Integer>` chứ không phải `Map<String, int>`.

### 1.2. Map không phải là Collection

`Map` thuộc Collections Framework nhưng **không** kế thừa `Collection`. Lý do rất đời thường: `Collection` có `add(một thứ)`, còn `Map` lúc nào cũng cần **hai thứ** đi với nhau. Xem lại [bài 1, mục 3.2](./01-overview.md#32-vì-sao-map-đứng-riêng).

Hệ quả là bạn không viết `for (... : map)` trực tiếp được. [Mục 3](#3-duyệt-map) sẽ chỉ cách duyệt.

### 1.3. Các cách tạo

```java
import java.util.HashMap;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> empty = new HashMap<>();                    // rỗng, thêm sau
        Map<String, Integer> fixed = Map.of("a", 1, "b", 2);             // có sẵn, không sửa được
        Map<String, Integer> big = Map.ofEntries(                        // nhiều hơn 10 cặp
                Map.entry("x", 24), Map.entry("y", 25));
        Map<String, Integer> editable = new HashMap<>(fixed);            // chép ra để sửa được
        editable.put("c", 3);

        System.out.println(empty.size() + " " + big.size() + " " + new TreeMap<>(editable));
    }
}
```

**Kết quả:**

```text
0 2 {a=1, b=2, c=3}
```

> [!NOTE]
> `Map.of` nhận tối đa 10 cặp, không cho `null`, không cho khóa trùng, và **thứ tự in ra có thể khác nhau giữa các lần chạy**. Vì vậy các ví dụ dưới đây hay chép sang `TreeMap` trước khi in, để kết quả của bạn giống trong bài.

---

## 2. Các thao tác cơ bản

### 2.1. Thêm, lấy, xóa

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> stock = new HashMap<>();

        System.out.println(stock.put("tea", 10));      // khóa mới: trả về null
        System.out.println(stock.put("tea", 25));      // khóa đã có: trả về giá trị CŨ
        System.out.println(stock);

        System.out.println(stock.get("tea") + " " + stock.get("coffee"));
        System.out.println(stock.containsKey("tea") + " " + stock.containsValue(25));
        System.out.println(stock.remove("tea") + " " + stock.remove("tea") + " " + stock.isEmpty());
    }
}
```

**Kết quả:**

```text
null
10
{tea=25}
25 null
true true
25 null true
```

![put lần đầu trả về null, put lần hai ghi đè và trả về giá trị cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/13-put.png)

| Phương thức | Làm gì | Trả về | Tốc độ với `HashMap` |
| :--- | :--- | :--- | :---: |
| `put(k, v)` | Thêm, hoặc **ghi đè** nếu khóa đã có | Giá trị cũ, hoặc `null` | `O(1)` |
| `get(k)` | Tra | Giá trị, hoặc `null` | `O(1)` |
| `containsKey(k)` | Có khóa này không? | `boolean` | `O(1)` |
| `containsValue(v)` | Có giá trị này không? | `boolean` | **`O(n)`** |
| `remove(k)` | Xóa cả cặp | Giá trị vừa xóa, hoặc `null` | `O(1)` |

`containsValue` phải nhìn từng cặp, giống như mở từng tủ để tìm chiếc ba lô đỏ.

### 2.2. null có hai nghĩa

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, String> phones = new HashMap<>();
        phones.put("An", null);                          // có An, nhưng chưa biết số

        System.out.println(phones.get("An") + " " + phones.containsKey("An"));
        System.out.println(phones.get("Binh") + " " + phones.containsKey("Binh"));

        Map<String, Integer> stock = new HashMap<>();
        try {
            int n = stock.get("tea");                    // null không đổi thành int được
        } catch (NullPointerException e) {
            System.out.println("NullPointerException");
        }
        System.out.println(stock.getOrDefault("tea", 0));
    }
}
```

**Kết quả:**

```text
null true
null false
NullPointerException
0
```

`get` trả về `null` có thể là **không có khóa**, hoặc **có khóa nhưng giá trị là `null`**. Chỉ `containsKey` phân biệt được.

> [!WARNING]
> `int n = map.get(key)` là chỗ sinh ra `NullPointerException` nhiều nhất khi dùng `Map`. Hãy tập thói quen viết `getOrDefault(key, 0)`. Và tốt nhất là **đừng bao giờ cất giá trị `null`** vào `Map`.

---

## 3. Duyệt Map

### 3.1. Ba khung nhìn

`Map` cho bạn nhìn nội dung theo ba cách:

![Một Map nhìn theo ba cách: keySet là cột trái, values là cột phải, entrySet là cả dòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/13-views.png)

```java
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> prices = new TreeMap<>(Map.of("latte", 45, "mocha", 50, "soda", 30));

        for (String name : prices.keySet()) {                          // chỉ cần khóa
            System.out.print(name + " ");
        }
        int total = 0;
        for (int price : prices.values()) {                            // chỉ cần giá trị
            total += price;
        }
        System.out.println("| total " + total);

        for (Map.Entry<String, Integer> e : prices.entrySet()) {       // cần cả hai
            System.out.println(e.getKey() + " costs " + e.getValue());
        }
        prices.forEach((name, price) -> System.out.print(name + "=" + price + " "));
        System.out.println();
    }
}
```

**Kết quả:**

```text
latte mocha soda | total 125
latte costs 45
mocha costs 50
soda costs 30
latte=45 mocha=50 soda=30
```

| Cần | Dùng | Kiểu |
| :--- | :--- | :--- |
| Chỉ khóa | `keySet()` | `Set<K>`, vì khóa không trùng |
| Chỉ giá trị | `values()` | `Collection<V>`, vì giá trị được trùng |
| Cả hai | `entrySet()`, hoặc `forEach` | `Set<Map.Entry<K, V>>` |

Cần cả hai thì đừng duyệt `keySet()` rồi gọi `get(key)` từng lần. Bạn đang bắt `Map` đi tìm lại thứ nó vừa đưa cho bạn. Với `HashMap` thì chênh lệch nhỏ, nhưng với `TreeMap` một triệu cặp, mình đo được chậm hơn gần gấp đôi.

> [!TIP]
> Thấy `Map.Entry<String, Integer>` dài quá thì viết `for (var e : prices.entrySet())`.

### 3.2. Sửa và xóa khi duyệt

Cả ba khung nhìn đều **dính với Map gốc**: xóa qua khung nhìn là xóa thật.

```java
import java.util.ConcurrentModificationException;
import java.util.HashMap;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> stock = new HashMap<>(Map.of("tea", 0, "milk", 7, "sugar", 0, "coffee", 3));

        try {
            for (String k : stock.keySet()) {
                if (stock.get(k) == 0) {
                    stock.remove(k);                       // sai: sửa Map khi đang duyệt
                }
            }
        } catch (ConcurrentModificationException e) {
            System.out.println("ConcurrentModificationException");
        }

        stock.values().removeIf(n -> n == 0);              // đúng: xóa mọi cặp có giá trị 0
        System.out.println(new TreeMap<>(stock));

        stock.replaceAll((name, n) -> n * 10);             // sửa mọi giá trị
        for (var e : stock.entrySet()) {
            e.setValue(e.getValue() + 1);                  // sửa giá trị khi duyệt: được
        }
        System.out.println(new TreeMap<>(stock));
    }
}
```

**Kết quả:**

```text
ConcurrentModificationException
{coffee=3, milk=7}
{coffee=31, milk=71}
```

**Quy tắc:** khi đang duyệt thì **sửa giá trị** được, còn **thêm hoặc xóa khóa** thì không. Xóa theo điều kiện thì dùng `removeIf` trên `keySet()`, `values()` hoặc `entrySet()`.

---

## 4. Những phương thức viết một dòng

Phần lớn code với `Map` là "nhìn xem có chưa, rồi làm một trong hai việc". Java 8 thêm một nhóm phương thức làm gọn đúng việc đó.

### 4.1. Ba cách đếm, cách nào cũng đúng

```java
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        String[] votes = {"An", "Chi", "An", "Binh", "An", "Chi"};

        Map<String, Integer> a = new TreeMap<>();
        for (String v : votes) {
            if (a.containsKey(v)) {                   // cách 1: dài, nhưng dễ hiểu nhất
                a.put(v, a.get(v) + 1);
            } else {
                a.put(v, 1);
            }
        }

        Map<String, Integer> b = new TreeMap<>();
        for (String v : votes) {
            b.put(v, b.getOrDefault(v, 0) + 1);       // cách 2: chưa có thì coi như 0
        }

        Map<String, Integer> c = new TreeMap<>();
        for (String v : votes) {
            c.merge(v, 1, Integer::sum);              // cách 3: chưa có thì 1, có rồi thì cộng
        }
        System.out.println(a + "\n" + b + "\n" + c);
    }
}
```

**Kết quả:**

```text
{An=3, Binh=1, Chi=2}
{An=3, Binh=1, Chi=2}
{An=3, Binh=1, Chi=2}
```

**Đi từng lá phiếu với cách 3:** An chưa có nên cất 1, Chi cất 1, An có rồi nên 1 + 1 = 2, Bình cất 1, An thành 3, Chi thành 2. Ba cách ra cùng kết quả. Mới học thì dùng cách 1 cho chắc, quen rồi thì chuyển sang `merge`. `Integer::sum` là cách gọi tắt của "cộng hai số lại".

### 4.2. merge: gộp cái mới vào cái cũ

`merge(khóa, giá trị mới, cách gộp)` đọc là: *"chưa có thì đặt giá trị mới vào. Có rồi thì gộp cũ với mới."*

![merge: chưa có An thì đặt 1, có An=2 rồi thì gộp 2 với 1 thành 3](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/13-merge.png)

"Cách gộp" không nhất thiết là phép cộng:

```java
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> best = new TreeMap<>();
        best.merge("An", 70, Math::max);
        best.merge("An", 95, Math::max);              // giữ điểm cao nhất
        best.merge("An", 80, Math::max);
        System.out.println(best);

        Map<String, String> notes = new TreeMap<>();
        notes.merge("Mon", "math", (old, more) -> old + ", " + more);
        notes.merge("Mon", "music", (old, more) -> old + ", " + more);
        System.out.println(notes);

        Map<String, Integer> stock = new TreeMap<>(Map.of("tea", 1));
        stock.merge("tea", -1, (old, d) -> old + d == 0 ? null : old + d);
        System.out.println(stock);                    // gộp ra null: xóa luôn khóa
    }
}
```

**Kết quả:**

```text
{An=95}
{Mon=math, music}
{}
```

**Đọc từng nhóm:** với `Math::max`, điểm của An đi từ 70 lên 95, rồi 80 nhỏ hơn 95 nên giữ 95. Với ghi chú, `old` là chữ đang có, `more` là chữ mới, nối lại thành `math, music`. Với kho, 1 + (-1) = 0 nên hàm trả về `null`, và `merge` hiểu `null` là "xóa khóa này đi".

### 4.3. computeIfAbsent: chưa có thì tạo

`computeIfAbsent(khóa, cách tạo)` đọc là: *"chưa có thì tạo rồi cất vào. Dù thế nào cũng trả về giá trị đang có."*

Nó sinh ra để dành cho `Map` có giá trị là một collection:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        Map<String, List<String>> classes = new TreeMap<>();

        // cách cũ: năm dòng cho mỗi lần thêm
        List<String> list = classes.get("12A");
        if (list == null) {
            list = new ArrayList<>();
            classes.put("12A", list);
        }
        list.add("An");

        // cách mới: một dòng
        classes.computeIfAbsent("12A", k -> new ArrayList<>()).add("Binh");
        classes.computeIfAbsent("12B", k -> new ArrayList<>()).add("Chi");
        System.out.println(classes);
    }
}
```

**Kết quả:**

```text
{12A=[An, Binh], 12B=[Chi]}
```

![computeIfAbsent: chưa có rổ 12B thì tạo rổ mới, có rồi thì lấy rổ đó ra, rồi add vào rổ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/13-compute.png)

### 4.4. Cả họ phương thức

| Phương thức | Khi **chưa có** khóa | Khi **đã có** khóa |
| :--- | :--- | :--- |
| `getOrDefault(k, d)` | Trả về `d`, **không cất** | Trả về giá trị |
| `putIfAbsent(k, v)` | Cất `v` | Giữ nguyên |
| `computeIfAbsent(k, f)` | Cất `f(k)` | Giữ nguyên, `f` không chạy |
| `computeIfPresent(k, f)` | Không làm gì | Thay bằng `f(k, cũ)` |
| `compute(k, f)` | Cất `f(k, null)` | Thay bằng `f(k, cũ)` |
| `merge(k, v, f)` | Cất `v` | Thay bằng `f(cũ, v)` |
| `replace(k, v)` | Không làm gì | Thay bằng `v` |

Với ba phương thức `compute` và `merge`: nếu hàm trả về `null` thì khóa bị **xóa**, hoặc không được thêm.

**Mẹo chọn:** đếm hay cộng dồn thì `merge`. Giá trị là `List`, `Set`, `Map` thì `computeIfAbsent`. Chỉ đọc thì `getOrDefault`. Ba phương thức này đủ cho gần như mọi việc.

> [!CAUTION]
> `map.getOrDefault(k, new ArrayList<>()).add(x)` là lỗi rất hay gặp. Danh sách mới được tạo ra, thêm `x`, rồi **bị vứt đi** vì `getOrDefault` không cất nó vào `Map`.

---

## 5. Ba mẫu dùng mãi

Hơn nửa số lần bạn dùng `Map` sẽ rơi vào một trong ba mẫu này.

![Ba mẫu: đếm ra số, gom nhóm ra danh sách, bảng tra ra một đối tượng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/13-patterns.png)

| Mẫu | Khóa | Giá trị | Công cụ |
| :--- | :--- | :--- | :--- |
| **Đếm** | Thứ cần đếm | Số lần | `merge(k, 1, Integer::sum)` |
| **Gom nhóm** | Tiêu chí chia nhóm | `List` các phần tử | `computeIfAbsent(k, ...).add(x)` |
| **Bảng tra** | Mã duy nhất | Một đối tượng | `put(x.id(), x)` |

### 5.1. Đếm

```java
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        Map<Character, Integer> count = new TreeMap<>();
        for (char c : "banana".toCharArray()) {
            count.merge(c, 1, Integer::sum);
        }
        System.out.println(count);
    }
}
```

**Kết quả:**

```text
{a=3, b=1, n=2}
```

**Đi từng chữ:** b, a, n, a, n, a. Chữ `a` gặp ba lần, `n` hai lần, `b` một lần. `"banana".toCharArray()` tách chuỗi thành từng ký tự để vòng lặp đi qua. Đổi chữ cái thành tên người, mã hàng, ngày tháng thì vẫn là đúng ba dòng này.

### 5.2. Gom nhóm

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

record Student(String name, String city, int score) { }

public class Main {
    public static void main(String[] args) {
        List<Student> students = List.of(
                new Student("An", "Hue", 8), new Student("Binh", "Da Nang", 6),
                new Student("Chi", "Hue", 9), new Student("Dung", "Da Nang", 7));

        Map<String, List<String>> byCity = new TreeMap<>();
        for (Student s : students) {
            byCity.computeIfAbsent(s.city(), k -> new ArrayList<>()).add(s.name());
        }
        System.out.println(byCity);
    }
}
```

**Kết quả:**

```text
{Da Nang=[Binh, Dung], Hue=[An, Chi]}
```

Đây chính là `GROUP BY` của [SQL](../../database/sql/04-sorting-and-grouping.md), chỉ khác là bạn tự tay chia rổ.

### 5.3. Bảng tra

Có danh sách 1.000 học sinh, cần tìm theo mã nhiều lần. Dò `List` mỗi lần là `O(n)`. Hãy lập bảng tra **một lần**, rồi mỗi lần tìm chỉ còn `O(1)`:

```java
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.function.Function;
import java.util.stream.Collectors;

record Student(int id, String name) { }

public class Main {
    public static void main(String[] args) {
        List<Student> students = List.of(new Student(7, "An"), new Student(3, "Binh"), new Student(9, "Chi"));

        Map<Integer, Student> byId = new HashMap<>();
        for (Student s : students) {
            byId.put(s.id(), s);
        }
        System.out.println(byId.get(3) + " " + byId.get(100));

        Map<Integer, Student> sameThing = students.stream()               // viết bằng Stream
                .collect(Collectors.toMap(Student::id, Function.identity()));
        System.out.println(sameThing.equals(byId));
    }
}
```

**Kết quả:**

```text
Student[id=3, name=Binh] null
true
```

`byId` không chép học sinh ra bản mới. `List` và `Map` cùng trỏ tới những đối tượng đó, nên lập bảng tra tốn ít hơn bạn nghĩ.

---

## 6. Sắp xếp Map theo giá trị

Không có loại `Map` nào tự xếp theo **giá trị**. `TreeMap` chỉ xếp theo **khóa**. Cách làm: đổ các cặp ra `List` rồi sắp xếp `List`.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> votes = Map.of("An", 12, "Binh", 30, "Chi", 12, "Dung", 25);

        List<Map.Entry<String, Integer>> list = new ArrayList<>(votes.entrySet());
        list.sort(Map.Entry.<String, Integer>comparingByValue(Comparator.reverseOrder())
                .thenComparing(Map.Entry.comparingByKey()));      // bằng phiếu thì theo tên
        System.out.println(list);

        Map<String, Integer> ranked = new LinkedHashMap<>();      // cất lại, giữ đúng thứ tự vừa xếp
        for (var e : list) {
            ranked.put(e.getKey(), e.getValue());
        }
        System.out.println(ranked);
    }
}
```

**Kết quả:**

```text
[Binh=30, Dung=25, An=12, Chi=12]
{Binh=30, Dung=25, An=12, Chi=12}
```

![Đổ các cặp ra List, sắp xếp theo giá trị, rồi cất vào LinkedHashMap](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/13-sort-by-value.png)

Cất lại vào `HashMap` thì mất hết công sắp xếp, vì `HashMap` không giữ thứ tự. Phải là `LinkedHashMap`, sẽ học ở [bài 15](./15-linked-hash-map.md).

Chỉ cần **vài phần tử đứng đầu** trong dữ liệu lớn thì dùng `PriorityQueue`, xem [bài 7, mục 6.1](./07-priority-queue.md#61-k-phần-tử-lớn-nhất).

---

## 7. Chọn gì làm khóa?

### 7.1. Hai điều kiện

1. **`equals` và `hashCode` đúng** (hoặc so sánh được, với `TreeMap`).
2. **Không thay đổi** khi đang làm khóa.

`String`, `Integer`, `Long`, `enum`, `LocalDate` và `record` có thuộc tính bất biến đều đạt cả hai. Mảng và lớp tự viết quên `hashCode` thì không.

### 7.2. Khóa ghép bằng record

Cần tra theo **hai** thông tin, ví dụ hàng và cột của rạp phim:

```java
import java.util.HashMap;
import java.util.Map;

record Seat(char row, int number) { }

public class Main {
    public static void main(String[] args) {
        Map<Seat, String> cinema = new HashMap<>();
        cinema.put(new Seat('C', 7), "An");
        cinema.put(new Seat('C', 8), "Binh");

        System.out.println(cinema.get(new Seat('C', 7)));       // đối tượng khác, nội dung giống
        System.out.println(cinema.putIfAbsent(new Seat('C', 8), "Chi") + " already sits there");

        Map<int[], String> broken = new HashMap<>();
        broken.put(new int[]{3, 7}, "An");
        System.out.println(broken.get(new int[]{3, 7}));        // mảng so theo địa chỉ
    }
}
```

**Kết quả:**

```text
An
Binh already sits there
null
```

![Khóa ghép Seat C 7 là một record, tạo đối tượng mới cùng nội dung vẫn tra ra](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/13-composite-key.png)

> [!TIP]
> Đừng ghép khóa bằng cách nối chuỗi như `row + number`. `"1" + "23"` và `"12" + "3"` cho ra cùng một khóa `"123"`. `record` vừa an toàn vừa rõ nghĩa.

### 7.3. Tra bằng sai kiểu

`get` nhận tham số kiểu `Object`, nên trình biên dịch **không** báo khi bạn đưa sai kiểu:

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<Long, String> users = new HashMap<>();
        users.put(1L, "An");
        System.out.println(users.get(1) + " " + users.get(1L));
    }
}
```

**Kết quả:**

```text
null An
```

`1` là `Integer`, `1L` là `Long`, hai lớp khác nhau thì `equals` trả về `false`.

---

## 8. Map không sửa được

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    static void tryPut(String label, Map<String, Integer> m) {
        try {
            m.put("new", 1);
            System.out.println(label + ": ok");
        } catch (UnsupportedOperationException e) {
            System.out.println(label + ": cannot change");
        }
    }

    public static void main(String[] args) {
        Map<String, Integer> origin = new HashMap<>();
        origin.put("a", 1);
        Map<String, Integer> copy = Map.copyOf(origin);                            // ảnh chụp
        Map<String, Integer> view = java.util.Collections.unmodifiableMap(origin); // cửa sổ kính

        tryPut("Map.of", Map.of("a", 1));
        tryPut("copyOf", copy);
        tryPut("unmodifiableMap", view);

        origin.put("b", 2);
        System.out.println("copy " + copy.size() + ", view " + view.size());

        try {
            Map.of("x", 1, "x", 2);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Map.of: cannot change
copyOf: cannot change
unmodifiableMap: cannot change
copy 1, view 2
duplicate key: x
```

- `Map.copyOf` là **bản chụp**: gốc đổi thì nó không đổi.
- `Collections.unmodifiableMap` là **cửa sổ kính**: không chạm vào được, nhưng thấy mọi thay đổi bên trong.

Trả `Map` nội bộ ra ngoài lớp thì trả `Map.copyOf(...)`, cùng lý do với [đóng gói](../oop/02-encapsulation.md).

---

## 9. Chọn loại Map nào?

| Bạn cần | Chọn |
| :--- | :--- |
| Tra cứu nhanh, không quan tâm thứ tự | **`HashMap`**, lựa chọn mặc định |
| Giữ thứ tự thêm vào, hoặc làm bộ nhớ đệm | `LinkedHashMap` |
| Khóa luôn được sắp xếp, tìm khóa gần nhất | `TreeMap` |
| Khóa là `enum` | `EnumMap` |
| Nhiều luồng cùng sửa | `ConcurrentHashMap` |
| Dữ liệu cố định, viết sẵn trong code | `Map.of` |

![Sơ đồ chọn Map: khóa enum, cần sắp xếp, cần giữ thứ tự, còn lại dùng HashMap](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/13-choose.png)

Cùng dữ liệu, ba loại cho ba thứ tự:

```java
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        for (Map<String, Integer> m : List.of(
                new HashMap<String, Integer>(), new LinkedHashMap<String, Integer>(), new TreeMap<String, Integer>())) {
            m.put("mango", 1);
            m.put("apple", 2);
            m.put("kiwi", 3);
            m.put("banana", 4);
            m.put("apple", 9);                          // ghi đè, không đổi vị trí
            System.out.println(m.getClass().getSimpleName() + " " + m);
        }
    }
}
```

**Kết quả:**

```text
HashMap {banana=4, apple=9, kiwi=3, mango=1}
LinkedHashMap {mango=1, apple=9, kiwi=3, banana=4}
TreeMap {apple=9, banana=4, kiwi=3, mango=1}
```

Đo với 1 triệu cặp có khóa là số nguyên ngẫu nhiên, trên máy của mình:

| Việc | `HashMap` | `LinkedHashMap` | `TreeMap` |
| :--- | ---: | ---: | ---: |
| `put` 1 triệu cặp | 200 tới 300 ms | 230 tới 770 ms | 1.500 tới 1.660 ms |
| `get` 1 triệu lần | 66 tới 74 ms | 57 tới 101 ms | 1.270 tới 1.640 ms |
| Bộ nhớ mỗi cặp | Khoảng 41 byte | Khoảng 51 byte | Khoảng 40 byte |

**`EnumMap`** dùng một mảng, mỗi hằng số một ô, nên không cần băm gì cả. Gọi `get` 50 triệu lần, mình đo được 76 tới 105 ms, so với 156 tới 193 ms của `HashMap`. Khóa là `enum` thì cứ dùng nó:

```java
import java.util.EnumMap;
import java.util.Map;

enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }

public class Main {
    public static void main(String[] args) {
        Map<Day, String> plan = new EnumMap<>(Day.class);
        plan.put(Day.SAT, "football");
        plan.put(Day.MON, "java");
        System.out.println(plan);                       // luôn theo thứ tự khai báo của enum
    }
}
```

**Kết quả:**

```text
{MON=java, SAT=football}
```

---

## 10. Bài toán

### 10.1. Hai số có tổng cho trước, trả về vị trí

[Bài 9, mục 9.3](./09-set.md#93-hai-số-có-tổng-cho-trước) chỉ hỏi "có không?" nên `Set` là đủ. Đề phỏng vấn nổi tiếng *Two Sum* hỏi thêm **ở vị trí nào**, nên phải nhớ kèm vị trí, và đó là việc của `Map`:

```java
import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;

public class Main {
    static int[] twoSum(int[] a, int target) {
        Map<Integer, Integer> seenAt = new HashMap<>();       // số đã gặp -> vị trí
        for (int i = 0; i < a.length; i++) {
            Integer j = seenAt.get(target - a[i]);            // số còn thiếu đã gặp chưa?
            if (j != null) {
                return new int[]{j, i};
            }
            seenAt.put(a[i], i);
        }
        return new int[0];
    }

    public static void main(String[] args) {
        System.out.println(Arrays.toString(twoSum(new int[]{8, 3, 11, 6}, 9)));
        System.out.println(Arrays.toString(twoSum(new int[]{3, 3}, 6)));
        System.out.println(Arrays.toString(twoSum(new int[]{1, 2}, 10)));
    }
}
```

**Kết quả:**

```text
[1, 3]
[0, 1]
[]
```

![Two Sum với 8, 3, 11, 6 và tổng 9: tới số 6 thì tra thấy 3 ở vị trí 1](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/13-two-sum.png)

### 10.2. Gom các từ đảo chữ

**Đề:** gom những từ gồm **cùng các chữ cái**: `eat`, `tea`, `ate` chung một nhóm.

**Ý tưởng:** đây là mẫu **gom nhóm**, chỉ còn thiếu khóa. Hai từ cùng nhóm phải ra cùng khóa. Sắp xếp các chữ cái trong từ là xong: cả ba từ đều thành `aet`.

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class Main {
    static String keyOf(String word) {
        char[] letters = word.toCharArray();
        Arrays.sort(letters);
        return new String(letters);
    }

    public static void main(String[] args) {
        Map<String, List<String>> groups = new TreeMap<>();
        for (String w : List.of("eat", "tea", "tan", "ate", "nat", "bat")) {
            groups.computeIfAbsent(keyOf(w), k -> new ArrayList<>()).add(w);
        }
        System.out.println(groups);
    }
}
```

**Kết quả:**

```text
{abt=[bat], aet=[eat, tea, ate], ant=[tan, nat]}
```

Bài học rút ra: gặp đề "gom những thứ giống nhau", hãy hỏi **"khóa nào làm chúng trùng nhau?"**. Tìm được khóa là giải xong.

### 10.3. Đảo ngược Map

**Đề:** có `Map` từ người sang phòng ban. Cần tra ngược từ phòng ban ra người.

Giá trị được phép trùng, nên khi đảo lại, mỗi khóa mới phải ứng với **một danh sách**:

```java
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        Map<String, String> deptOf = new TreeMap<>(Map.of("An", "IT", "Binh", "Sales", "Chi", "IT"));

        Map<String, List<String>> membersOf = new TreeMap<>();
        deptOf.forEach((person, dept) ->
                membersOf.computeIfAbsent(dept, k -> new ArrayList<>()).add(person));
        System.out.println(membersOf);
    }
}
```

**Kết quả:**

```text
{IT=[An, Chi], Sales=[Binh]}
```

Đảo thành `Map<String, String>` thì `Chi` sẽ ghi đè `An`, và bạn mất dữ liệu mà không có lỗi nào.

---

## 11. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 11.1. Rổ bị vứt đi

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, List<Integer>> m = new HashMap<>();
        m.getOrDefault("a", new ArrayList<>()).add(1);
        m.computeIfAbsent("b", k -> new ArrayList<>()).add(2);
        System.out.println(m);
    }
}
```

**Kết quả:**

```text
{b=[2]}
```

`getOrDefault` chỉ cho mượn giá trị mặc định, không cất vào.

### 11.2. Ai còn, ai mất?

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> m = new HashMap<>();
        m.put("a", 1);
        m.put("b", 2);
        m.put("c", 1);
        m.values().remove(1);                 // xóa MỘT cặp có giá trị 1
        System.out.println(m.size());
        m.keySet().retainAll(java.util.Set.of("b"));
        System.out.println(m);
    }
}
```

**Kết quả:**

```text
2
{b=2}
```

`values()` là khung nhìn, `remove` trên nó xóa cặp **đầu tiên** gặp được có giá trị đó.

### 11.3. Hai Map có bằng nhau không?

```java
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> a = new HashMap<>();
        a.put("x", 1);
        a.put("y", 2);
        Map<String, Integer> b = new LinkedHashMap<>();
        b.put("y", 2);
        b.put("x", 1);
        System.out.println(a.equals(b) + " " + (a.hashCode() == b.hashCode()));
    }
}
```

**Kết quả:**

```text
true true
```

`equals` của `Map` chỉ hỏi "có cùng các cặp không?". Khác lớp, khác thứ tự đều không sao.

### 11.4. putIfAbsent trả về gì?

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> m = new HashMap<>();
        System.out.println(m.putIfAbsent("a", 1) + " " + m.putIfAbsent("a", 2));
        System.out.println(m.computeIfAbsent("b", k -> 5) + " " + m.computeIfAbsent("b", k -> 9));
    }
}
```

**Kết quả:**

```text
null 1
5 5
```

Đây là bẫy nhỏ: `putIfAbsent` trả về giá trị **trước đó** (lần đầu là `null`), còn `computeIfAbsent` trả về giá trị **hiện tại**. Vì vậy nối `.add(...)` sau `putIfAbsent` sẽ bị `NullPointerException` ở lần đầu.

---

## 12. Ví dụ tổng hợp: báo cáo cuối ngày của quán trà sữa

**Yêu cầu:** từ danh sách đơn hàng trong ngày, in ra:

- Mỗi món bán được bao nhiêu ly.
- Doanh thu theo từng khung giờ.
- Hai món bán chạy nhất.
- Mỗi khách đã thử những món nào, và ai là khách chi nhiều nhất.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.TreeMap;
import java.util.TreeSet;

record Order(String customer, String drink, int cups, int hour) { }

class DailyReport {
    private final Map<String, Integer> menu;                                    // bảng tra: món -> giá
    private final Map<String, Integer> cupsByDrink = new HashMap<>();           // đếm
    private final Map<Integer, Integer> revenueByHour = new TreeMap<>();        // cộng dồn, xếp theo giờ
    private final Map<String, Set<String>> drinksByCustomer = new TreeMap<>();  // gom nhóm, bỏ trùng
    private final Map<String, Integer> spentByCustomer = new HashMap<>();
    private final Map<String, Integer> unknown = new TreeMap<>();               // món không có trong thực đơn

    DailyReport(Map<String, Integer> menu) {
        this.menu = Map.copyOf(menu);
    }

    void add(Order o) {
        Integer price = menu.get(o.drink());
        if (price == null) {
            unknown.merge(o.drink(), 1, Integer::sum);
            return;
        }
        int money = price * o.cups();
        cupsByDrink.merge(o.drink(), o.cups(), Integer::sum);
        revenueByHour.merge(o.hour(), money, Integer::sum);
        spentByCustomer.merge(o.customer(), money, Integer::sum);
        drinksByCustomer.computeIfAbsent(o.customer(), k -> new TreeSet<>()).add(o.drink());
    }

    static List<String> top(Map<String, Integer> m, int n) {
        List<Map.Entry<String, Integer>> list = new ArrayList<>(m.entrySet());
        list.sort(Map.Entry.<String, Integer>comparingByValue(Comparator.reverseOrder())
                .thenComparing(Map.Entry.comparingByKey()));
        List<String> names = new ArrayList<>();
        for (var e : list.subList(0, Math.min(n, list.size()))) {
            names.add(e.getKey() + " " + e.getValue());
        }
        return names;
    }

    void print() {
        System.out.println("cups:     " + new TreeMap<>(cupsByDrink));
        System.out.println("by hour:  " + revenueByHour);
        System.out.println("top 2:    " + top(cupsByDrink, 2));
        System.out.println("tried:    " + drinksByCustomer);
        System.out.println("best fan: " + top(spentByCustomer, 1));
        System.out.println("unknown:  " + unknown);
    }
}

public class Main {
    public static void main(String[] args) {
        DailyReport report = new DailyReport(Map.of("milk tea", 40, "peach tea", 45, "latte", 50));
        List.of(new Order("An", "milk tea", 2, 9),
                new Order("Binh", "latte", 1, 9),
                new Order("An", "peach tea", 1, 14),
                new Order("Chi", "milk tea", 3, 14),
                new Order("Binh", "latte", 1, 15),
                new Order("An", "milk tea", 1, 15),
                new Order("Chi", "cola", 1, 15)).forEach(report::add);
        report.print();
    }
}
```

**Kết quả:**

```text
cups:     {latte=2, milk tea=6, peach tea=1}
by hour:  {9=130, 14=165, 15=90}
top 2:    [milk tea 6, latte 2]
tried:    {An=[milk tea, peach tea], Binh=[latte], Chi=[milk tea]}
best fan: [An 165]
unknown:  {cola=1}
```

![Một đơn hàng đi qua bốn Map: đếm ly, cộng tiền theo giờ, cộng tiền theo khách, gom món theo khách](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/13-report.png)

**Nhìn lại:**

- Đi qua danh sách đơn **đúng một lần**, mỗi đơn cập nhật vài `Map`. Có một triệu đơn vẫn chạy nhanh.
- Cả ba mẫu ở mục 5 đều có mặt: `menu` là bảng tra, `cupsByDrink` là đếm, `drinksByCustomer` là gom nhóm.
- `revenueByHour` là `TreeMap` vì báo cáo cần **giờ tăng dần**. Những `Map` khác không cần thứ tự nên là `HashMap`.
- Món lạ không làm chương trình sập, vì đã kiểm tra `null` trước khi nhân giá.

**Tự thử thêm:** khách mua từ 3 ly cùng loại trở lên trong ngày được tặng một ly. Gợi ý: khóa ghép `record(customer, drink)`.

---

## 13. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `int n = map.get(k)` khi chưa có khóa | `NullPointerException`. Dùng `getOrDefault` |
| 2 | `getOrDefault(k, new ArrayList<>()).add(x)` | Mất dữ liệu. Dùng `computeIfAbsent` |
| 3 | `putIfAbsent(k, new ArrayList<>()).add(x)` | `NullPointerException` ở lần đầu |
| 4 | Quên rằng `put` ghi đè | Mất giá trị cũ. Dùng `putIfAbsent` hoặc `merge` |
| 5 | Xóa khóa trong vòng for-each | `ConcurrentModificationException`. Dùng `removeIf` |
| 6 | Tra bằng sai kiểu: `get(1)` trên `Map<Long, ...>` | Luôn `null` |
| 7 | Dùng mảng, hoặc đối tượng sửa được làm khóa | Không tra lại được |
| 8 | Sắp xếp theo giá trị rồi cất vào `HashMap` | Mất thứ tự. Dùng `LinkedHashMap` |
| 9 | Dựa vào thứ tự in ra của `HashMap`, `Map.of` | Lúc này lúc khác |
| 10 | Đảo khóa với giá trị mà không để ý giá trị trùng | Mất dữ liệu. Đảo ra danh sách |
| 11 | Gọi `containsValue` nhiều lần | Mỗi lần `O(n)`. Lập thêm một `Map` ngược |
| 12 | `map.put(...)` trên `Map.of(...)` | `UnsupportedOperationException` |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - `Map` lưu các **cặp khóa và giá trị**. Khóa không trùng, giá trị được trùng.
> - `put` ghi đè và trả về giá trị cũ. `get` trả về `null` khi không có.
> - Chỉ đọc thì `getOrDefault`, đếm thì `merge`, gom nhóm thì `computeIfAbsent`.
> - Duyệt cả khóa lẫn giá trị thì dùng `entrySet()`. Đang duyệt thì chỉ được sửa giá trị, không thêm xóa khóa.
> - Ba mẫu: **đếm**, **gom nhóm**, **bảng tra**.
> - Sắp xếp theo giá trị: đổ ra `List`, sắp xếp, cất vào `LinkedHashMap`.
> - Khóa phải có `equals`, `hashCode` đúng và bất biến. Khóa ghép thì dùng `record`.
> - Mặc định `HashMap`. Giữ thứ tự thêm: `LinkedHashMap`. Xếp theo khóa: `TreeMap`. Khóa `enum`: `EnumMap`.

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 15.1. Dễ: Đoán kết quả: put trả về gì?

```java
import java.util.Map;
import java.util.TreeMap;

public class Main {
    public static void main(String[] args) {
        Map<String, Integer> stock = new TreeMap<>();
        System.out.println(stock.put("pen", 5));
        System.out.println(stock.put("pen", 8));
        System.out.println(stock.getOrDefault("cup", 0) + " " + stock.containsKey("cup"));

        stock.merge("pen", 2, Integer::sum);
        stock.merge("cup", 2, Integer::sum);
        System.out.println(stock);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`put` trả về giá trị **cũ**, chưa có thì là `null`. `getOrDefault` chỉ đọc, không thêm khóa. `merge` thì thêm mới khi khóa chưa có.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
null
5
0 false
{cup=2, pen=10}
```

Sau `getOrDefault("cup", 0)`, khóa `cup` vẫn **chưa** có trong `Map`. Nó chỉ xuất hiện nhờ `merge` ở dưới.

</details>

### 15.2. Vừa: Bảng điểm theo môn

Cho danh sách điểm thi. In điểm trung bình của từng môn, tên môn theo bảng chữ cái, một chữ số lẻ.

```java
record Score(String student, String subject, double value) { }

List<Score> scores = List.of(
        new Score("An", "Math", 8), new Score("Binh", "Math", 6),
        new Score("An", "Art", 9), new Score("Chi", "Math", 10));
```

**Kết quả cần in ra:**

```text
Art: 9.0 (1 scores)
Math: 8.0 (3 scores)
```

<details>
<summary><b>Gợi ý</b></summary>

Gom điểm về từng môn: `Map<String, List<Double>>` với `computeIfAbsent`. Gom xong mới tính trung bình từng nhóm.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

record Score(String student, String subject, double value) {
}

public class Main {
    public static void main(String[] args) {
        List<Score> scores = List.of(
                new Score("An", "Math", 8), new Score("Binh", "Math", 6),
                new Score("An", "Art", 9), new Score("Chi", "Math", 10));

        Map<String, List<Double>> bySubject = new TreeMap<>();
        for (Score s : scores) {
            bySubject.computeIfAbsent(s.subject(), k -> new ArrayList<>()).add(s.value());
        }

        bySubject.forEach((subject, values) -> {
            double sum = 0;
            for (double v : values) {
                sum += v;
            }
            System.out.printf("%s: %.1f (%d scores)%n", subject, sum / values.size(), values.size());
        });
    }
}
```

Không thể tính trung bình dần dần bằng cách lấy trung bình của trung bình cũ và điểm mới. Phải giữ đủ các điểm, hoặc giữ **tổng** và **số lượng**.

</details>

### 15.3. Khó: Ai bầu cho ai?

Có danh sách phiếu bầu theo thứ tự thời gian. Tìm người thắng: nhiều phiếu nhất, bằng phiếu thì ai **đạt tới số phiếu đó trước** sẽ thắng. Chỉ duyệt danh sách phiếu một lần.

**Kết quả cần in ra** cho phiếu `B, A, A, B, C`:

```text
A wins with 2
```

<details>
<summary><b>Gợi ý</b></summary>

Vừa đếm vừa giữ người dẫn đầu. Chỉ thay người dẫn đầu khi có người đạt số phiếu **lớn hơn hẳn**, không phải lớn hơn hoặc bằng. `merge` trả về giá trị mới, dùng luôn được.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        List<String> votes = List.of("B", "A", "A", "B", "C");

        Map<String, Integer> counts = new HashMap<>();
        String leader = null;
        int most = 0;
        for (String name : votes) {
            int count = counts.merge(name, 1, Integer::sum);
            if (count > most) {
                most = count;
                leader = name;
            }
        }
        System.out.println(leader + " wins with " + most);
    }
}
```

A và B cùng 2 phiếu, nhưng A đạt 2 phiếu trước (ở phiếu thứ ba). Nếu đếm xong mới duyệt `HashMap` để tìm lớn nhất thì người thắng phụ thuộc vào thứ tự ngăn, và thông tin "ai đạt trước" đã mất.

</details>

---

## 16. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> <code>Map</code> lưu trữ cái gì?</summary>

Các cặp khóa và giá trị. Mỗi khóa ứng với đúng một giá trị. Giống cuốn danh bạ: tra theo tên thì ra số điện thoại.

</details>

<details>
<summary><b>Câu 2:</b> Khóa có được trùng không? Giá trị có được trùng không?</summary>

Khóa không được trùng. Giá trị thì được. `put` lần nữa với khóa đã có thì giá trị cũ bị thay. Hai người vẫn có thể ở chung một địa chỉ.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao <code>Map</code> không kế thừa <code>Collection</code>?</summary>

Vì `Collection` làm việc với từng phần tử một (`add(e)`), còn `Map` luôn cần hai thứ đi cùng nhau.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao không viết được <code>Map&lt;String, int&gt;</code>?</summary>

Generics chỉ nhận kiểu tham chiếu, nên phải dùng `Integer`. Java tự đổi qua lại giữa `int` và `Integer`, nên vẫn viết `map.put("tea", 5)` như thường.

</details>

### Thao tác

<details>
<summary><b>Câu 5:</b> <code>put</code> trả về gì?</summary>

Giá trị cũ của khóa đó, hoặc `null` nếu trước đó chưa có. Nhờ vậy vừa ghi vừa biết được đã có ai ở đó chưa, không cần gọi `get` trước.

</details>

<details>
<summary><b>Câu 6:</b> <code>get</code> trả về <code>null</code> có nghĩa là gì?</summary>

Hoặc không có khóa, hoặc có khóa nhưng giá trị là `null`. Dùng `containsKey` để phân biệt.

</details>

<details>
<summary><b>Câu 7:</b> <code>int n = map.get("x")</code> nguy hiểm ở đâu?</summary>

Không có khóa thì `get` trả về `null`, đổi `null` sang `int` gây `NullPointerException`.

</details>

<details>
<summary><b>Câu 8:</b> Tốc độ của <code>containsKey</code> và <code>containsValue</code> trên <code>HashMap</code>?</summary>

`containsKey` trung bình `O(1)`, `containsValue` là `O(n)` vì phải nhìn từng cặp.

</details>

<details>
<summary><b>Câu 9:</b> <code>getOrDefault(k, d)</code> có thêm khóa vào <code>Map</code> không?</summary>

Không. Nó chỉ trả về `d`. Muốn vừa lấy vừa cất vào luôn thì dùng `computeIfAbsent`.

</details>

### Duyệt

<details>
<summary><b>Câu 10:</b> Ba khung nhìn của <code>Map</code> là gì, trả về kiểu gì?</summary>

`keySet()` trả về `Set<K>`, `values()` trả về `Collection<V>`, `entrySet()` trả về `Set<Map.Entry<K, V>>`.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao <code>values()</code> không phải là <code>Set</code>?</summary>

Vì giá trị được phép trùng. Trả về `Set` thì hai người cùng 9 điểm sẽ bị gộp thành một, tính tổng hay đếm đều sai.

</details>

<details>
<summary><b>Câu 12:</b> Cần cả khóa lẫn giá trị thì duyệt thế nào?</summary>

Duyệt `entrySet()` hoặc `forEach`, không duyệt `keySet()` rồi gọi `get` từng lần.

</details>

<details>
<summary><b>Câu 13:</b> Xóa mọi cặp có giá trị bằng 0 thế nào?</summary>

`map.values().removeIf(v -> v == 0)`. `values()` là khung nhìn nên xóa ở đó là xóa cả cặp trong `Map`. Cần xét cả khóa thì dùng `entrySet().removeIf(...)`.

</details>

<details>
<summary><b>Câu 14:</b> Đang duyệt <code>entrySet()</code>, gọi <code>e.setValue(...)</code> có được không?</summary>

Được, vì chỉ sửa giá trị. Thêm hoặc xóa khóa thì mới bị `ConcurrentModificationException`.

</details>

### Phương thức gọn

<details>
<summary><b>Câu 15:</b> Đếm số lần xuất hiện bằng một dòng?</summary>

`map.merge(x, 1, Integer::sum)`. Lần đầu cất 1, những lần sau cộng thêm 1. `x` có thể là một từ, một ký tự hay một mã sản phẩm.

</details>

<details>
<summary><b>Câu 16:</b> <code>merge(k, v, f)</code> làm gì?</summary>

Chưa có khóa thì cất `v`. Có rồi thì thay bằng `f(cũ, v)`. Nếu `f` trả về `null` thì xóa khóa.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao <code>getOrDefault(k, new ArrayList&lt;&gt;()).add(x)</code> làm mất dữ liệu?</summary>

Danh sách mới không được cất vào `Map`. Phải dùng `computeIfAbsent`.

</details>

<details>
<summary><b>Câu 18:</b> <code>putIfAbsent</code> và <code>computeIfAbsent</code> khác nhau thế nào?</summary>

`putIfAbsent` nhận sẵn giá trị và trả về giá trị trước đó. `computeIfAbsent` nhận một hàm, chỉ chạy khi cần, và trả về giá trị hiện tại.

</details>

<details>
<summary><b>Câu 19:</b> <code>compute(k, f)</code> nhận gì khi khóa chưa có?</summary>

Giá trị cũ được truyền vào `f` là `null`. Vì vậy phải viết `(k, old) -> old == null ? 1 : old + 1`. Quên kiểm tra là bị `NullPointerException`.

</details>

### Mẫu và khóa

<details>
<summary><b>Câu 20:</b> Ba mẫu dùng <code>Map</code> hay gặp nhất là gì?</summary>

Đếm, gom nhóm, và lập bảng tra. Đếm thì dùng `merge`, gom nhóm thì dùng `computeIfAbsent`, bảng tra thì chỉ cần `put` và `get`.

</details>

<details>
<summary><b>Câu 21:</b> Gom các từ đảo chữ như <code>eat</code>, <code>tea</code>, <code>ate</code> thì khóa là gì?</summary>

Các chữ cái của từ sau khi sắp xếp, ở đây là `aet`. Các từ đảo chữ của nhau luôn cho cùng một khóa, nên tự rơi vào cùng một nhóm.

</details>

<details>
<summary><b>Câu 22:</b> Khóa tốt cần những điều kiện gì?</summary>

`equals` và `hashCode` đúng, và không thay đổi khi đang làm khóa.

</details>

<details>
<summary><b>Câu 23:</b> Cần khóa gồm hàng và cột thì làm sao?</summary>

Tạo một `record` có hai thuộc tính đó. Ví dụ `record Cell(int row, int col) { }`. `record` có sẵn `equals` và `hashCode` đúng, lại không sửa được.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao không nên ghép khóa bằng cách nối chuỗi?</summary>

Các cặp khác nhau có thể nối ra cùng một chuỗi, như `1` với `23` và `12` với `3`.

</details>

<details>
<summary><b>Câu 25:</b> Đảo <code>Map</code> người sang phòng ban thành phòng ban sang người thì giá trị nên có kiểu gì?</summary>

`List` hoặc `Set`, vì nhiều người có thể cùng phòng ban. Giá trị là một `String` đơn thì người sau ghi đè người trước, mỗi phòng chỉ còn lại một người.

</details>

### Lựa chọn

<details>
<summary><b>Câu 26:</b> Sắp xếp một <code>Map</code> theo giá trị thế nào?</summary>

Đổ `entrySet()` ra `List`, sắp xếp bằng `Map.Entry.comparingByValue()`, rồi cất vào `LinkedHashMap` nếu cần.

</details>

<details>
<summary><b>Câu 27:</b> Khi nào dùng <code>HashMap</code>, <code>LinkedHashMap</code>, <code>TreeMap</code>?</summary>

Mặc định `HashMap`. Cần giữ thứ tự thêm thì `LinkedHashMap`. Cần khóa sắp xếp hoặc tìm khóa gần nhất thì `TreeMap`.

</details>

<details>
<summary><b>Câu 28:</b> Khóa là <code>enum</code> thì dùng gì và vì sao?</summary>

`EnumMap`, vì bên trong là một mảng, nhanh, gọn, và duyệt theo thứ tự khai báo.

</details>

<details>
<summary><b>Câu 29:</b> <code>Map.copyOf</code> khác <code>Collections.unmodifiableMap</code> ở điểm nào?</summary>

`copyOf` là bản chụp, gốc đổi thì nó không đổi. `unmodifiableMap` là khung nhìn, vẫn thấy thay đổi của gốc.

</details>

<details>
<summary><b>Câu 30:</b> Một <code>HashMap</code> và một <code>LinkedHashMap</code> chứa cùng các cặp thì <code>equals</code> ra gì?</summary>

`true`. `equals` của `Map` không xét loại và không xét thứ tự.

</details>

---

| [« Bài 12: Tập hợp sắp xếp (TreeSet)](./12-tree-set.md) | [Về đầu trang](#bài-13-bảng-tra-cứu-map) | [Bài 14: Bảng tra cứu băm (HashMap) »](./14-hash-map.md) |
| :--- | :---: | ---: |
