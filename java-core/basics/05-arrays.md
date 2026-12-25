# Bài 5: Mảng (Arrays)

> **Java Core · Nhập môn · Bài 5/9**
>
> [Bài 1](./01-java-basics.md#7-mảng-nhiều-giá-trị-trong-một-biến) đã cho bạn biết mảng là vỉ trứng đánh số từ 0. Bài này đi tiếp: mảng nằm trong bộ nhớ ra sao mà lấy phần tử thứ một triệu cũng nhanh như lấy phần tử đầu, vì sao `b = a` không phải là sao chép, lớp `Arrays` có sẵn những gì, và ba kiểu giải bài phỏng vấn trên mảng gặp đi gặp lại: hai con trỏ, cửa sổ trượt, tổng cộng dồn.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích vì sao `a[i]` luôn nhanh như nhau
- [x] Sao chép mảng đúng cách, phân biệt sao chép nông và sâu
- [x] Dùng thành thạo `Arrays`: in, sắp xếp, tìm, so sánh, điền
- [x] Làm việc với mảng hai chiều, kể cả khi các hàng dài ngắn khác nhau
- [x] Nhận ra và giải ba dạng bài mảng hay gặp khi phỏng vấn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Mảng))
    Bộ nhớ
      Các ô nằm liền nhau
      Kích thước cố định
      Là một đối tượng
    Lớp Arrays
      toString
      sort
      binarySearch
      copyOf
    Sao chép
      Gán không phải sao chép
      Nông và sâu
    Nhiều chiều
      Mảng của mảng
      Hàng dài ngắn khác nhau
    Dạng bài
      Hai con trỏ
      Cửa sổ trượt
      Tổng cộng dồn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **dãy tủ gửi đồ** ở siêu thị: các tủ liền nhau, đánh số, mỗi tủ to bằng nhau. Biết số là đi thẳng tới, không cần mở từng tủ.
> 2. Khi dạy phần sao chép, đưa hai học sinh hai **chìa khóa của cùng một tủ**. Em này bỏ cái mũ vào, em kia mở ra thấy mũ. Đó là `b = a`.
> 3. Ba dạng bài ở [mục 6](#6-ba-dạng-bài-hay-gặp) hãy làm trên giấy trước, dùng hai ngón tay làm hai con trỏ.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Nhập môn Java](./01-java-basics.md) mục 6 và 7.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Mảng trong bộ nhớ](#1-mảng-trong-bộ-nhớ)
2. [Lớp Arrays: những thứ có sẵn](#2-lớp-arrays-những-thứ-có-sẵn)
3. [Sao chép](#3-sao-chép)
4. [Mảng hai chiều](#4-mảng-hai-chiều)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Ba dạng bài hay gặp](#6-ba-dạng-bài-hay-gặp)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp: thống kê doanh thu](#8-ví-dụ-tổng-hợp-thống-kê-doanh-thu)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Siêu thị đầu ngõ có một dãy **tủ gửi đồ**: 100 cái, dính liền nhau, cái nào cũng rộng đúng 40 phân, đánh số từ 0.

Khách cầm phiếu số 57. Nhân viên không đi dọc dãy tủ đếm từng cái. Anh nhẩm: *đầu dãy, cộng 57 lần 40 phân*, rồi bước thẳng tới. Số 3 hay số 99 cũng **nhanh như nhau**.

Nhưng dãy tủ có ba cái dở:

- Muốn có **101 tủ** thì chịu. Bên cạnh là bức tường. Phải đặt làm một dãy mới dài hơn ở chỗ khác, rồi chuyển hết đồ sang.
- Hai vợ chồng, mỗi người giữ một **chìa khóa của cùng một dãy**. Vợ lấy cái túi ra, chồng mở tủ thì không còn túi nữa.
- Có người đọc số 100 (dãy chỉ tới 99). Nhân viên bước tới, đụng tường.

Và đây là phần tương ứng:

- Nhẩm rồi bước thẳng tới là **truy cập O(1)**.
- Không nới được là **kích thước cố định**. `ArrayList` tự lo chuyện đặt dãy mới cho bạn.
- Hai chìa khóa là **`b = a`**: hai biến, một mảng.
- Đụng tường là **`ArrayIndexOutOfBoundsException`**.

![Dãy tủ liền nhau đánh số từ 0, tính ra vị trí rồi bước thẳng tới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/05-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Phần tử (element)** | Một giá trị trong mảng | Đồ trong một tủ |
| **Chỉ số (index)** | Số thứ tự, bắt đầu từ 0 | Số trên cánh tủ |
| **O(1), O(n)** | Nhanh như nhau dù mảng dài bao nhiêu, và chậm dần theo độ dài | Đi thẳng tới tủ, và mở lần lượt từng tủ |
| **Sao chép nông (shallow)** | Chép các ô, nhưng đồ bên trong dùng chung | Photo danh sách địa chỉ nhà |
| **Sao chép sâu (deep)** | Chép luôn cả thứ bên trong | Xây hẳn một dãy nhà y hệt |
| **Jagged array** | Mảng hai chiều có các hàng dài ngắn khác nhau | Rạp hát, hàng đầu ít ghế hơn hàng cuối |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1 | In, sắp xếp, tìm kiếm, sao chép mảng |
| **Lần hai** | 3.2, 4, 6, 8 | Giải được các bài mảng cơ bản khi phỏng vấn |
| **Khi ôn phỏng vấn** | 5, 7 | Trả lời câu hỏi về `asList`, `ArrayStoreException`, so với `ArrayList` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Mảng trong bộ nhớ

### 1.1. Các ô nằm liền nhau

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] a = {5, 3, 8};                     // biết sẵn giá trị
        int[] b = new int[4];                    // biết số ô, chưa biết giá trị
        String[] names = new String[2];
        boolean[] seats = new boolean[2];
        System.out.println(Arrays.toString(a) + " length " + a.length);
        System.out.println(Arrays.toString(b) + " " + Arrays.toString(names) + " " + Arrays.toString(seats));
        System.out.println(a[a.length - 1]);     // phần tử cuối
    }
}
```

**Kết quả:**

```text
[5, 3, 8] length 3
[0, 0, 0, 0] [null, null] [false, false]
8
```

`new` xong thì các ô đã có giá trị mặc định: số là `0`, `boolean` là `false`, đối tượng là `null`. Mảng `String` vừa tạo **chưa có chuỗi nào**, chỉ có hai ô `null`.

Vì các ô bằng nhau và liền nhau, máy tính địa chỉ của `a[i]` bằng một phép nhân và một phép cộng: *đầu mảng + i × kích thước ô*. Mảng có một tỷ phần tử cũng chỉ mất chừng đó. Đây là lý do `a[i]` là O(1), và cũng là lý do chỉ số bắt đầu từ **0**: ô đầu tiên cách đầu mảng 0 bước.

![Biến a chứa địa chỉ, ở đó có độ dài và các ô liền nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/05-memory.png)

### 1.2. Kích thước cố định, và length

`length` của mảng là một thuộc tính (không có ngoặc), không đổi được. `String` thì là `length()`, `List` thì là `size()`. Ba cách khác nhau, người mới nào cũng nhầm.

Muốn "nới" thì phải tạo mảng mới dài hơn rồi chép sang: `a = Arrays.copyOf(a, a.length * 2)`. [ArrayList](../collections/03-array-list.md) làm đúng việc này thay bạn.

---

## 2. Lớp Arrays: những thứ có sẵn

### 2.1. In, sắp xếp, tìm

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] a = {5, 3, 8, 1};
        System.out.println(a.toString().startsWith("[I@"));      // in thẳng thì ra thứ khó hiểu
        System.out.println(Arrays.toString(a));

        Arrays.sort(a);                                          // sửa ngay trên mảng gốc
        System.out.println(Arrays.toString(a));
        System.out.println(Arrays.binarySearch(a, 5));           // chỉ đúng khi ĐÃ sắp xếp
        System.out.println(Arrays.binarySearch(a, 4));           // không có: số âm

        int[] filled = new int[3];
        Arrays.fill(filled, 7);
        System.out.println(Arrays.toString(filled));
        System.out.println(Arrays.stream(a).sum() + " " + Arrays.stream(a).max().getAsInt());
    }
}
```

**Kết quả:**

```text
true
[5, 3, 8, 1]
[1, 3, 5, 8]
2
-3
[7, 7, 7]
17 8
```

`binarySearch` không thấy thì trả về `-(vị trí nên chèn) - 1`. Ở đây 4 nên chèn vào vị trí 2, nên ra -3. Chỉ cần nhớ: **âm là không có**.

### 2.2. Sắp xếp theo ý mình

```java
import java.util.Arrays;
import java.util.Comparator;

public class Main {
    public static void main(String[] args) {
        String[] names = {"Binh", "an", "Chi", "Dung"};
        Arrays.sort(names);
        System.out.println(Arrays.toString(names));               // chữ hoa đứng trước chữ thường
        Arrays.sort(names, String.CASE_INSENSITIVE_ORDER);
        System.out.println(Arrays.toString(names));
        Arrays.sort(names, Comparator.comparing(String::length).thenComparing(Comparator.reverseOrder()));
        System.out.println(Arrays.toString(names));

        Integer[] scores = {7, 9, 5};                             // phải là Integer, không phải int
        Arrays.sort(scores, Comparator.reverseOrder());
        System.out.println(Arrays.toString(scores));
    }
}
```

**Kết quả:**

```text
[Binh, Chi, Dung, an]
[an, Binh, Chi, Dung]
[an, Chi, Dung, Binh]
[9, 7, 5]
```

`Comparator` chỉ làm việc với **đối tượng**, nên `int[]` không sắp giảm dần trực tiếp được. Hai cách: dùng `Integer[]`, hoặc sắp tăng rồi đi ngược từ cuối.

### 2.3. So sánh

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] a = {1, 2};
        int[] b = {1, 2};
        System.out.println((a == b) + " " + a.equals(b) + " " + Arrays.equals(a, b));
        int[][] x = {{1}, {2}};
        int[][] y = {{1}, {2}};
        System.out.println(Arrays.equals(x, y) + " " + Arrays.deepEquals(x, y));
        System.out.println(Arrays.mismatch(new int[]{1, 2, 3}, new int[]{1, 9, 3}));     // chỗ khác nhau đầu tiên
    }
}
```

**Kết quả:**

```text
false false true
false true
1
```

Mảng không ghi đè `equals`, nên `a.equals(b)` y như `a == b`. Luôn dùng `Arrays.equals`, và `deepEquals` với mảng nhiều chiều.

---

## 3. Sao chép

### 3.1. Gán không phải là sao chép

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] a = {1, 2, 3};
        int[] same = a;                                      // thêm một chìa khóa
        int[] copy = a.clone();                              // dãy tủ mới
        int[] longer = Arrays.copyOf(a, 5);                  // chép và nới
        int[] middle = Arrays.copyOfRange(a, 1, 3);          // từ 1 tới trước 3
        a[0] = 99;
        System.out.println(Arrays.toString(same));
        System.out.println(Arrays.toString(copy) + " " + Arrays.toString(longer) + " " + Arrays.toString(middle));

        int[] target = new int[6];
        System.arraycopy(a, 0, target, 2, 3);                // nguồn, từ đâu, đích, vào đâu, mấy ô
        System.out.println(Arrays.toString(target));
    }
}
```

**Kết quả:**

```text
[99, 2, 3]
[1, 2, 3] [1, 2, 3, 0, 0] [2, 3]
[0, 0, 99, 2, 3, 0]
```

### 3.2. Sao chép nông

```java
import java.util.Arrays;

public class Main {
    static class Box {
        String content;

        Box(String content) {
            this.content = content;
        }
    }

    public static void main(String[] args) {
        Box[] a = {new Box("tea"), new Box("cake")};
        Box[] copy = a.clone();
        copy[0].content = "EMPTY";                           // sửa ĐỒ bên trong
        copy[1] = new Box("milk");                           // thay cả ô
        System.out.println(a[0].content + " " + a[1].content);

        int[][] grid = {{1, 2}, {3, 4}};
        int[][] shallow = grid.clone();
        int[][] deep = Arrays.stream(grid).map(int[]::clone).toArray(int[][]::new);
        grid[0][0] = 9;
        System.out.println(shallow[0][0] + " " + deep[0][0]);
    }
}
```

**Kết quả:**

```text
EMPTY cake
9 1
```

![Sao chép nông: hai mảng khác nhau nhưng các ô chỉ tới cùng những đối tượng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/05-shallow.png)

`clone` chép các **ô**. Với mảng đối tượng, trong ô là **địa chỉ**, nên hai mảng cùng chỉ tới những chiếc hộp cũ. Mảng hai chiều là mảng của các mảng, nên cũng dính chuyện này. Chi tiết hơn ở bài [Sao chép đối tượng](../oop/14-object-copying.md).

---

## 4. Mảng hai chiều

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[][] grid = new int[2][3];                     // 2 hàng, 3 cột
        grid[1][2] = 7;
        System.out.println(Arrays.deepToString(grid));

        int[][] triangle = new int[4][];                  // chỉ định số hàng, từng hàng tạo sau
        for (int r = 0; r < triangle.length; r++) {
            triangle[r] = new int[r + 1];
            triangle[r][0] = triangle[r][r] = 1;
            for (int c = 1; c < r; c++) {
                triangle[r][c] = triangle[r - 1][c - 1] + triangle[r - 1][c];
            }
        }
        for (int[] row : triangle) {
            System.out.println(Arrays.toString(row));
        }
    }
}
```

**Kết quả:**

```text
[[0, 0, 0], [0, 0, 7]]
[1]
[1, 1]
[1, 2, 1]
[1, 3, 3, 1]
```

![Mảng hai chiều thật ra là một mảng chứa các mảng, mỗi hàng dài bao nhiêu cũng được](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/05-jagged.png)

Trong Java không có "bảng" thật sự, chỉ có **mảng chứa mảng**. Vì vậy mỗi hàng có thể dài khác nhau, và khi duyệt phải hỏi độ dài của **từng hàng**: `grid[r].length`, đừng dùng `grid[0].length` cho mọi hàng nếu không chắc.

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Arrays.asList có hai cái bẫy

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        String[] a = {"x", "y"};
        List<String> view = Arrays.asList(a);           // khung nhìn lên chính mảng đó
        view.set(0, "CHANGED");
        System.out.println(a[0]);
        try {
            view.add("z");
        } catch (UnsupportedOperationException e) {
            System.out.println("cannot add");
        }
        System.out.println(Arrays.asList(new int[]{1, 2, 3}).size());      // một phần tử: cả cái mảng
        System.out.println(new ArrayList<>(Arrays.asList(a)));             // muốn sửa được thì bọc lại
    }
}
```

**Kết quả:**

```text
CHANGED
cannot add
1
[CHANGED, y]
```

`asList` trả về một `List` **không đổi được kích thước**, và dùng chung dữ liệu với mảng. Với `int[]`, generics không nhận `int`, nên nó coi cả mảng là một phần tử. Đổi `int[]` thành danh sách thì `Arrays.stream(a).boxed().toList()`.

### 5.2. Mảng kiểm tra kiểu lúc chạy

```java
public class Main {
    public static void main(String[] args) {
        Object[] things = new String[2];        // được phép: String[] là một Object[]
        things[0] = "ok";
        try {
            things[1] = 42;                     // biên dịch được, chạy thì nổ
        } catch (ArrayStoreException e) {
            System.out.println("ArrayStoreException: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
ArrayStoreException: java.lang.Integer
```

Đây là một quyết định thiết kế từ thời Java chưa có generics. `List<String>` thì không gán được cho `List<Object>`, nên lỗi lộ ra ngay khi biên dịch. Đọc thêm ở [Wildcard](../generics/04-wildcards.md).

### 5.3. Mảng hay ArrayList?

| | Mảng | `ArrayList` |
| :--- | :--- | :--- |
| Kích thước | Cố định | Tự nới |
| Chứa `int` trực tiếp | Có | Không, phải là `Integer` |
| Phương thức có sẵn | Không, nhờ `Arrays` | `add`, `remove`, `contains`... |
| In ra đẹp | Không | Có |
| Dùng khi | Biết trước số lượng, thuật toán, hiệu năng | **Mặc định trong ứng dụng** |

### 5.4. Arrays.sort dùng thuật toán gì?

Với kiểu nguyên thủy: một biến thể của Quicksort (Dual-Pivot). Với đối tượng: **TimSort**, một biến thể của Merge Sort. Cả hai trung bình là O(n log n). Đối tượng cần TimSort vì nó **ổn định**: hai phần tử bằng nhau giữ nguyên thứ tự cũ. Với `int` thì hai số 5 không phân biệt được nên không cần ổn định.

---

## 6. Ba dạng bài hay gặp

### 6.1. Hai con trỏ

**Đề:** mảng đã sắp xếp, tìm hai số có tổng bằng `target`. Thử mọi cặp là O(n²). Dùng hai ngón tay, một ở đầu, một ở cuối:

```java
import java.util.Arrays;

public class Main {
    static int[] twoSum(int[] sorted, int target) {
        int left = 0;
        int right = sorted.length - 1;
        while (left < right) {
            int sum = sorted[left] + sorted[right];
            if (sum == target) {
                return new int[]{left, right};
            }
            if (sum < target) {
                left++;                    // cần tổng lớn hơn
            } else {
                right--;                   // cần tổng nhỏ hơn
            }
        }
        return new int[0];
    }

    public static void main(String[] args) {
        System.out.println(Arrays.toString(twoSum(new int[]{1, 3, 4, 6, 8, 11}, 10)));
        System.out.println(Arrays.toString(twoSum(new int[]{1, 2}, 100)));
    }
}
```

**Kết quả:**

```text
[2, 3]
[]
```

![Hai con trỏ từ hai đầu tiến vào giữa, tổng nhỏ thì dời trái, tổng lớn thì dời phải](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/basics/05-two-pointers.png)

Mỗi bước loại được một phần tử, nên chỉ O(n). Vì sao bỏ được `left` khi tổng còn nhỏ? Vì `left` đã ghép với số **lớn nhất còn lại** mà vẫn chưa đủ, thì ghép với ai cũng không đủ.

### 6.2. Cửa sổ trượt

**Đề:** doanh thu từng ngày, tìm `k` ngày **liên tiếp** có tổng lớn nhất.

```java
public class Main {
    static int bestWindow(int[] a, int k) {
        int sum = 0;
        for (int i = 0; i < k; i++) {
            sum += a[i];
        }
        int best = sum;
        for (int i = k; i < a.length; i++) {
            sum += a[i] - a[i - k];         // thêm ngày mới, bỏ ngày cũ
            best = Math.max(best, sum);
        }
        return best;
    }

    public static void main(String[] args) {
        System.out.println(bestWindow(new int[]{2, 1, 5, 1, 3, 2}, 3));
    }
}
```

**Kết quả:**

```text
9
```

Hai cửa sổ cạnh nhau chỉ khác nhau hai phần tử. Không cộng lại từ đầu, chỉ thêm một, bớt một: O(n) thay vì O(n × k).

### 6.3. Tổng cộng dồn

**Đề:** trả lời hàng nghìn câu hỏi "tổng từ ngày `l` tới ngày `r` là bao nhiêu?".

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] a = {3, 1, 4, 1, 5};
        int[] prefix = new int[a.length + 1];             // prefix[i] = tổng của i phần tử đầu
        for (int i = 0; i < a.length; i++) {
            prefix[i + 1] = prefix[i] + a[i];
        }
        System.out.println(Arrays.toString(prefix));
        System.out.println(prefix[4] - prefix[1]);        // tổng a[1..3]
    }
}
```

**Kết quả:**

```text
[0, 3, 4, 8, 9, 14]
6
```

Chuẩn bị một lần O(n), sau đó mỗi câu hỏi chỉ là **một phép trừ**. Giống đọc công tơ điện: tiền tháng này là số cuối tháng trừ số đầu tháng, không ai cộng từng ngày.

---

## 7. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 7.1. Truyền mảng vào phương thức

```java
import java.util.Arrays;

public class Main {
    static void change(int[] x) {
        x[0] = 100;
        x = new int[]{7, 7};
        x[1] = 200;
    }

    public static void main(String[] args) {
        int[] a = {1, 2};
        change(a);
        System.out.println(Arrays.toString(a));
    }
}
```

**Kết quả:**

```text
[100, 2]
```

Dòng đầu sửa vào mảng thật. Dòng hai cho `x` chỉ sang mảng khác, từ đó trở đi không liên quan tới `a`. Chi tiết ở [bài 6](./06-pass-by-value.md).

### 7.2. for-each có sửa được không?

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] a = {1, 2, 3};
        for (int x : a) {
            x *= 10;
        }
        System.out.println(Arrays.toString(a));
        Arrays.setAll(a, i -> a[i] * 10);
        System.out.println(Arrays.toString(a));
    }
}
```

**Kết quả:**

```text
[1, 2, 3]
[10, 20, 30]
```

`x` là **bản sao** của từng phần tử. Muốn sửa mảng thì dùng chỉ số, hoặc `Arrays.setAll`.

### 7.3. Mảng độ dài 0

```java
public class Main {
    static int first(int... numbers) {
        return numbers.length == 0 ? -1 : numbers[0];
    }

    public static void main(String[] args) {
        int[] empty = {};
        System.out.println(empty.length + " " + first() + " " + first(empty) + " " + first(8, 9));
    }
}
```

**Kết quả:**

```text
0 -1 -1 8
```

`int...` (varargs) thật ra là một mảng. Không truyền gì thì nhận mảng rỗng, **không phải** `null`. Phương thức trả về mảng cũng nên trả mảng rỗng thay vì `null`.

---

## 8. Ví dụ tổng hợp: thống kê doanh thu

```java
import java.util.Arrays;

class SalesReport {
    private final int[] sales;

    SalesReport(int[] sales) {
        if (sales.length == 0) {
            throw new IllegalArgumentException("No data");
        }
        this.sales = sales.clone();                       // giữ bản riêng, ngoài kia sửa không ảnh hưởng
    }

    int total() {
        int sum = 0;
        for (int s : sales) {
            sum += s;
        }
        return sum;
    }

    double median() {
        int[] sorted = sales.clone();                     // không phá thứ tự ngày của dữ liệu gốc
        Arrays.sort(sorted);
        int mid = sorted.length / 2;
        return sorted.length % 2 == 1 ? sorted[mid] : (sorted[mid - 1] + sorted[mid]) / 2.0;
    }

    int bestDay() {
        int best = 0;                                     // giữ VỊ TRÍ, không giữ giá trị
        for (int i = 1; i < sales.length; i++) {
            if (sales[i] > sales[best]) {
                best = i;
            }
        }
        return best;
    }

    void chart() {
        int max = sales[bestDay()];
        for (int i = 0; i < sales.length; i++) {
            System.out.printf("day %d | %-10s %d%n", i + 1, "#".repeat(sales[i] * 10 / max), sales[i]);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        int[] raw = {120, 80, 200, 150, 60, 200, 90};
        SalesReport report = new SalesReport(raw);
        raw[0] = 999_999;                                 // thử phá từ bên ngoài
        report.chart();
        System.out.println("total " + report.total() + ", median " + report.median()
                + ", best day " + (report.bestDay() + 1));
    }
}
```

**Kết quả:**

```text
day 1 | ######     120
day 2 | ####       80
day 3 | ########## 200
day 4 | #######    150
day 5 | ###        60
day 6 | ########## 200
day 7 | ####       90
total 900, median 120.0, best day 3
```

Hai lần `clone` trong ví dụ có hai lý do khác nhau: lần đầu để **bảo vệ dữ liệu** khỏi bên ngoài ([đóng gói](../oop/02-encapsulation.md#6-đóng-gói-thuộc-tính-kiểu-tham-chiếu)), lần hai vì `Arrays.sort` **sửa trên mảng gốc**.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | `for (i = 0; i <= a.length; i++)` | Vượt ra ngoài. Dùng `<` |
| 2 | In mảng bằng `println(a)` | Ra `[I@1b6d3586`. Dùng `Arrays.toString` |
| 3 | `b = a` rồi tưởng đã sao chép | Sửa `b` là sửa `a`. Dùng `clone()` |
| 4 | So bằng `a == b` hay `a.equals(b)` | Luôn so địa chỉ. `Arrays.equals` |
| 5 | `binarySearch` trên mảng chưa sắp | Kết quả vô nghĩa, không báo lỗi |
| 6 | `Arrays.asList(a).add(x)` | `UnsupportedOperationException`. Bọc bằng `new ArrayList<>(...)` |
| 7 | `Arrays.asList(intArray)` | Danh sách một phần tử. Dùng `stream(a).boxed()` |
| 8 | Tạo `new User[5]` rồi gọi `users[0].getName()` | Ô đang là `null`. Phải tạo từng đối tượng |
| 9 | Khởi tạo `max = 0` khi tìm số lớn nhất | Sai với mảng toàn số âm. Khởi tạo bằng `a[0]` |
| 10 | Dùng `grid[0].length` cho mọi hàng | Sai với mảng có hàng dài ngắn khác nhau |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Các ô **liền nhau, bằng nhau** nên `a[i]` là O(1). Kích thước **cố định**.
> - Gán chỉ thêm một biến cùng trỏ vào mảng đó. Sao chép thì `clone()`, `copyOf`, `copyOfRange`.
> - `clone()` là sao chép **nông**: đối tượng bên trong dùng chung.
> - `Arrays`: `toString`, `sort`, `binarySearch`, `fill`, `equals`, `stream`. Nhiều chiều thì `deepToString`, `deepEquals`.
> - Mảng hai chiều là mảng của các mảng.
> - Ba dạng bài: **hai con trỏ**, **cửa sổ trượt**, **tổng cộng dồn**.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Đảo ngược tại chỗ

Đảo ngược mảng `{1, 2, 3, 4, 5}` mà **không** tạo mảng mới.

**Kết quả cần in ra:**

```text
[5, 4, 3, 2, 1]
```

<details>
<summary><b>Gợi ý</b></summary>

Hai con trỏ ở hai đầu, đổi chỗ, tiến vào giữa. Dừng khi gặp nhau.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Arrays;

public class Main {
    static void reverse(int[] a) {
        for (int i = 0, j = a.length - 1; i < j; i++, j--) {
            int tmp = a[i];
            a[i] = a[j];
            a[j] = tmp;
        }
    }

    public static void main(String[] args) {
        int[] a = {1, 2, 3, 4, 5};
        reverse(a);
        System.out.println(Arrays.toString(a));
    }
}
```

Đổi chỗ cần một biến tạm, giống đổi nước giữa hai ly thì cần ly thứ ba.

</details>

### 11.2. Vừa: Dồn số 0 về cuối

`{0, 1, 0, 3, 12}` thành `{1, 3, 12, 0, 0}`, giữ thứ tự các số khác 0, không tạo mảng mới (LeetCode 283).

**Kết quả cần in ra:**

```text
[1, 3, 12, 0, 0]
```

<details>
<summary><b>Gợi ý</b></summary>

Một biến `write` ghi nhớ chỗ sẽ đặt số khác 0 tiếp theo. Đi hết một lượt, rồi điền 0 vào phần còn lại.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Arrays;

public class Main {
    static void moveZeroes(int[] a) {
        int write = 0;
        for (int x : a) {
            if (x != 0) {
                a[write++] = x;
            }
        }
        Arrays.fill(a, write, a.length, 0);
    }

    public static void main(String[] args) {
        int[] a = {0, 1, 0, 3, 12};
        moveZeroes(a);
        System.out.println(Arrays.toString(a));
    }
}
```

Vừa đọc vừa ghi trên cùng một mảng mà không hỏng, vì `write` không bao giờ vượt qua chỗ đang đọc.

</details>

### 11.3. Khó: Xoay ma trận

Xoay ma trận vuông 3x3 theo chiều kim đồng hồ 90 độ, ngay tại chỗ (LeetCode 48).

**Kết quả cần in ra** cho `{{1,2,3},{4,5,6},{7,8,9}}`:

```text
[7, 4, 1]
[8, 5, 2]
[9, 6, 3]
```

<details>
<summary><b>Gợi ý</b></summary>

Hai bước: lật theo **đường chéo** (đổi chỗ `[r][c]` với `[c][r]`), rồi đảo ngược **từng hàng**.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.Arrays;

public class Main {
    static void rotate(int[][] m) {
        int n = m.length;
        for (int r = 0; r < n; r++) {
            for (int c = r + 1; c < n; c++) {            // chỉ nửa trên đường chéo, không thì đổi hai lần
                int tmp = m[r][c];
                m[r][c] = m[c][r];
                m[c][r] = tmp;
            }
        }
        for (int[] row : m) {
            for (int i = 0, j = n - 1; i < j; i++, j--) {
                int tmp = row[i];
                row[i] = row[j];
                row[j] = tmp;
            }
        }
    }

    public static void main(String[] args) {
        int[][] m = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
        rotate(m);
        for (int[] row : m) {
            System.out.println(Arrays.toString(row));
        }
    }
}
```

Vòng trong bắt đầu từ `r + 1`. Bắt đầu từ 0 thì mỗi cặp bị đổi hai lần, ma trận trở về như cũ.

</details>

---

## 12. Câu hỏi ôn tập

### Bộ nhớ

<details>
<summary><b>Câu 1:</b> Vì sao lấy <code>a[i]</code> là O(1)?</summary>

Các ô bằng nhau và liền nhau, nên địa chỉ tính ra được bằng một phép nhân và một phép cộng, không cần đi qua các ô trước.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao chỉ số bắt đầu từ 0?</summary>

Chỉ số là khoảng cách tới đầu mảng. Ô đầu tiên cách đầu mảng 0 bước.

</details>

<details>
<summary><b>Câu 3:</b> Mảng trong Java là kiểu nguyên thủy hay đối tượng?</summary>

Đối tượng, kể cả `int[]`. Biến mảng chứa địa chỉ và có thể `null`.

</details>

<details>
<summary><b>Câu 4:</b> <code>new String[3]</code> chứa gì?</summary>

Ba ô `null`, chưa có chuỗi nào. Gọi `a[0].length()` ngay là `NullPointerException`.

</details>

<details>
<summary><b>Câu 5:</b> <code>length</code>, <code>length()</code>, <code>size()</code> dùng cho gì?</summary>

Mảng dùng `length`, `String` dùng `length()`, collection dùng `size()`.

</details>

<details>
<summary><b>Câu 6:</b> Muốn mảng dài thêm thì làm sao?</summary>

Không nới được, phải tạo mảng mới rồi chép: `Arrays.copyOf(a, newLength)`. Cần nới thường xuyên thì dùng `ArrayList`.

</details>

### Lớp Arrays

<details>
<summary><b>Câu 7:</b> In mảng một chiều và hai chiều bằng gì?</summary>

`Arrays.toString` và `Arrays.deepToString`. In thẳng thì ra tên kiểu và mã băm, như `[I@1b6d3586`.

</details>

<details>
<summary><b>Câu 8:</b> <code>Arrays.sort(a)</code> trả về gì?</summary>

Không trả về gì (`void`), nó sửa ngay trên mảng gốc. Cần giữ thứ tự cũ thì `clone` trước.

</details>

<details>
<summary><b>Câu 9:</b> <code>binarySearch</code> cần điều kiện gì?</summary>

Mảng phải đã sắp xếp tăng dần. Chưa sắp thì nó trả kết quả sai mà không báo lỗi.

</details>

<details>
<summary><b>Câu 10:</b> <code>binarySearch</code> trả về số âm nghĩa là gì?</summary>

Không tìm thấy. Giá trị là `-(vị trí nên chèn) - 1`.

</details>

<details>
<summary><b>Câu 11:</b> Sắp xếp <code>int[]</code> giảm dần thế nào?</summary>

`Comparator` không dùng được với `int`. Sắp tăng rồi đi ngược, hoặc đổi sang `Integer[]`.

</details>

<details>
<summary><b>Câu 12:</b> <code>a.equals(b)</code> với hai mảng so gì?</summary>

So địa chỉ, y như `==`. So nội dung thì `Arrays.equals(a, b)`.

</details>

<details>
<summary><b>Câu 13:</b> <code>Arrays.sort</code> dùng thuật toán gì?</summary>

Nguyên thủy dùng Dual-Pivot Quicksort, đối tượng dùng TimSort. Cả hai khoảng O(n log n).

</details>

<details>
<summary><b>Câu 14:</b> Vì sao đối tượng cần thuật toán ổn định?</summary>

Để hai phần tử bằng nhau giữ thứ tự cũ: sắp theo tên rồi sắp theo điểm thì trong cùng điểm vẫn theo tên.

</details>

### Sao chép

<details>
<summary><b>Câu 15:</b> <code>int[] b = a;</code> có sao chép mảng không?</summary>

Không. Hai biến cùng chỉ tới một mảng, sửa qua biến này thì biến kia thấy.

</details>

<details>
<summary><b>Câu 16:</b> Kể ba cách sao chép mảng?</summary>

`a.clone()`, `Arrays.copyOf(a, n)`, `System.arraycopy(...)`. Cách cuối dùng khi chép vào giữa một mảng có sẵn.

</details>

<details>
<summary><b>Câu 17:</b> Sao chép nông là gì?</summary>

Chép các ô, nhưng ô chứa địa chỉ nên hai mảng dùng chung các đối tượng bên trong.

</details>

<details>
<summary><b>Câu 18:</b> <code>grid.clone()</code> với mảng hai chiều có an toàn không?</summary>

Không. Chỉ chép mảng ngoài, các hàng vẫn dùng chung. Phải `clone` từng hàng.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao constructor nhận mảng nên <code>clone</code>?</summary>

Người gọi vẫn giữ mảng gốc và có thể sửa sau đó. Có bản riêng thì dữ liệu bên trong không bị đổi lén.

</details>

### Chi tiết

<details>
<summary><b>Câu 20:</b> Hai cái bẫy của <code>Arrays.asList</code>?</summary>

Không thêm, xóa được, và sửa phần tử thì mảng gốc đổi theo. Muốn danh sách độc lập thì `new ArrayList<>(Arrays.asList(a))`.

</details>

<details>
<summary><b>Câu 21:</b> <code>Arrays.asList(new int[]{1,2,3}).size()</code> ra mấy?</summary>

`1`. Generics không nhận `int` nên cả mảng được coi là một phần tử.

</details>

<details>
<summary><b>Câu 22:</b> <code>ArrayStoreException</code> xảy ra khi nào?</summary>

Khi gán `String[]` cho biến `Object[]` rồi bỏ vào một `Integer`. Biên dịch được, chạy mới lỗi.

</details>

<details>
<summary><b>Câu 23:</b> Khi nào chọn mảng thay vì <code>ArrayList</code>?</summary>

Khi biết trước số lượng, làm việc với nhiều số nguyên thủy, hoặc viết thuật toán cần nhanh. Còn lại mặc định `ArrayList`.

</details>

<details>
<summary><b>Câu 24:</b> Mảng hai chiều trong Java thực chất là gì?</summary>

Mảng chứa các mảng. Vì vậy mỗi hàng có thể dài khác nhau.

</details>

<details>
<summary><b>Câu 25:</b> Trong for-each, gán <code>x = 10</code> có sửa mảng không?</summary>

Không, `x` là bản sao của phần tử. Dùng chỉ số `a[i] = 10`.

</details>

<details>
<summary><b>Câu 26:</b> Gọi <code>first()</code> với tham số <code>int... numbers</code> thì <code>numbers</code> là gì?</summary>

Mảng rỗng, độ dài 0, không phải `null`.

</details>

### Dạng bài

<details>
<summary><b>Câu 27:</b> Khi nào nghĩ tới hai con trỏ?</summary>

Mảng đã sắp xếp, cần tìm cặp thỏa điều kiện, hoặc cần đảo, dồn phần tử tại chỗ.

</details>

<details>
<summary><b>Câu 28:</b> Khi nào nghĩ tới cửa sổ trượt?</summary>

Đề hỏi về một đoạn **liên tiếp**: tổng lớn nhất của k phần tử, đoạn dài nhất thỏa điều kiện.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào nghĩ tới tổng cộng dồn?</summary>

Có nhiều câu hỏi về tổng của một đoạn trên dữ liệu không đổi. Mỗi câu chỉ còn một phép trừ.

</details>

<details>
<summary><b>Câu 30:</b> Tìm số lớn nhất nên khởi tạo <code>max</code> bằng gì?</summary>

Bằng `a[0]`, hoặc `Integer.MIN_VALUE`. Khởi tạo bằng 0 thì sai với mảng toàn số âm.

</details>

---

| [« Bài 4: Toán tử](./04-operators.md) | [Về đầu trang](#bài-5-mảng-arrays) | [Bài 6: Truyền tham trị »](./06-pass-by-value.md) |
| :--- | :---: | ---: |
