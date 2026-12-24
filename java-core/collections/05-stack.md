# Bài 5: Ngăn xếp (Stack)

> **Java Core · Collections · Bài 5/17**
>
> Ngăn xếp có lẽ là cấu trúc dữ liệu đơn giản nhất: chỉ thêm và lấy ra ở **một đầu**. Đơn giản vậy mà nó đứng sau nút Ctrl+Z, nút lùi của trình duyệt, và chính việc các phương thức Java gọi lẫn nhau. Bài này cũng trả lời một câu phỏng vấn rất quen: *vì sao Java có sẵn lớp `Stack` mà ai cũng khuyên đừng dùng?*

**Sau bài này bạn sẽ nắm được:**

- [x] Quy tắc vào sau ra trước, và ba thao tác `push`, `pop`, `peek`
- [x] Dùng `ArrayDeque` làm ngăn xếp cho đúng
- [x] Vì sao không nên dùng lớp `Stack`
- [x] Tự viết ngăn xếp bằng mảng và bằng nút
- [x] Call stack là gì, và vì sao đệ quy có thể gây `StackOverflowError`
- [x] Năm bài toán ngăn xếp kinh điển
- [x] Viết chức năng hoàn tác và làm lại

**Bản đồ bài học:**

```mermaid
mindmap
  root((Stack))
    Quy tắc
      Vào sau ra trước
      push
      pop
      peek
    Trong Java
      ArrayDeque
      Lớp Stack cũ
    Bên trong
      Mảng
      Nút
    Call stack
      Gọi phương thức
      Đệ quy
      Tràn ngăn xếp
    Bài toán
      Ngoặc hợp lệ
      Tính biểu thức
      Lớn hơn kế tiếp
    Ứng dụng
      Hoàn tác
      Làm lại
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **chồng đĩa**: đặt lên trên cùng, lấy cũng từ trên cùng. Không ai rút chiếc đĩa ở giữa.
> 2. Khi dạy, dùng một chồng sách thật. Mỗi học sinh lần lượt đặt lên một cuốn, rồi hỏi: "muốn lấy cuốn đầu tiên thì phải làm gì?"
> 3. Dấu hiệu nhận ra bài toán ngăn xếp: đề có chữ **"gần nhất"**, "vừa rồi", "lồng nhau", hoặc "quay lại".

> [!NOTE]
> **Kiến thức cần có trước:** [Tổng quan Collections](./01-overview.md) và [ArrayList](./03-array-list.md). Mục 4.2 dùng tới [nút](./04-linked-list.md#3-bên-trong-linkedlist-có-gì).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Ngăn xếp là gì?](#1-ngăn-xếp-là-gì)
2. [Dùng ngăn xếp trong Java](#2-dùng-ngăn-xếp-trong-java)
3. [Vì sao không nên dùng lớp Stack?](#3-vì-sao-không-nên-dùng-lớp-stack)
4. [Tự viết ngăn xếp](#4-tự-viết-ngăn-xếp)
5. [Call stack: ngăn xếp có sẵn trong mọi chương trình](#5-call-stack-ngăn-xếp-có-sẵn-trong-mọi-chương-trình)
6. [Năm bài toán kinh điển](#6-năm-bài-toán-kinh-điển)
7. [Ví dụ tổng hợp: hoàn tác và làm lại](#7-ví-dụ-tổng-hợp-hoàn-tác-và-làm-lại)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn rửa chén. Rửa xong chiếc nào thì úp lên **trên cùng** chồng đĩa. Tới bữa ăn, bạn lấy đĩa từ **trên cùng** xuống. Chiếc rửa sau cùng lại được dùng đầu tiên, còn chiếc rửa đầu tiên nằm tận dưới đáy.

Không ai rút chiếc đĩa ở giữa, vì cả chồng sẽ đổ.

Giờ nghĩ tới Ctrl+Z. Bạn gõ chữ, tô đậm, rồi đổi màu. Bấm Ctrl+Z, việc nào được hủy trước? **Đổi màu**, việc bạn vừa làm sau cùng. Bấm nữa thì tới tô đậm. Mỗi thao tác của bạn là một chiếc đĩa được úp lên chồng, và Ctrl+Z là lấy chiếc trên cùng xuống.

![Chồng đĩa và danh sách thao tác trong trình soạn thảo: cái đặt lên sau cùng được lấy ra đầu tiên](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/05-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Ngăn xếp (stack)** | Chỉ thêm và lấy ở một đầu | Chồng đĩa |
| **LIFO** | *Last In, First Out*: vào sau, ra trước | Người vào thang máy sau cùng ra đầu tiên |
| **Đỉnh (top)** | Phần tử nằm trên cùng | Chiếc đĩa trên cùng |
| **`push`** | Đặt lên đỉnh | Úp thêm một chiếc đĩa |
| **`pop`** | Lấy phần tử ở đỉnh ra | Lấy chiếc trên cùng |
| **`peek`** | Nhìn phần tử ở đỉnh mà không lấy | Liếc xem chiếc trên cùng màu gì |
| **Call stack** | Ngăn xếp Java dùng để nhớ đang chạy tới đâu | Chồng giấy ghi việc đang làm dở |
| **Đệ quy** | Phương thức tự gọi lại chính nó | Soi gương trong gương |
| **Tràn ngăn xếp** | Call stack đầy, chương trình báo lỗi | Chồng giấy cao tới trần nhà |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1, 5.1, 6.1, 6.2 | Dùng được ngăn xếp và giải bài ngoặc hợp lệ |
| **Lần hai** | 3.2, 3.3, 4, 5.2, 6.3, 7 | Hiểu bên trong, viết được hoàn tác và làm lại |
| **Khi ôn phỏng vấn** | 5.3, 6.4, 6.5, 8 | Giải các bài nâng cao và câu đố |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Ngăn xếp là gì?

### 1.1. Vào sau, ra trước

**Ngăn xếp** (stack) là nhóm phần tử mà bạn chỉ được thêm và lấy ra ở **một đầu**, gọi là **đỉnh**. Hệ quả là phần tử vào sau cùng sẽ ra đầu tiên, viết tắt là **LIFO** (*Last In, First Out*).

Nghe như một sự hạn chế, nhưng chính sự hạn chế đó làm nó hữu ích: bạn không cần nhớ "cái gì đứng ở đâu", ngăn xếp luôn trả lại đúng **thứ gần đây nhất**.

### 1.2. Ba thao tác

![push đặt phần tử lên đỉnh, peek chỉ nhìn, pop lấy phần tử ở đỉnh ra](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/05-operations.png)

| Thao tác | Việc làm | Tốc độ |
| :--- | :--- | :---: |
| `push(x)` | Đặt `x` lên đỉnh | `O(1)` |
| `pop()` | Lấy phần tử ở đỉnh ra và trả về nó | `O(1)` |
| `peek()` | Xem phần tử ở đỉnh, không lấy ra | `O(1)` |

### 1.3. Bạn đã dùng ngăn xếp ở đâu?

| Ở đâu | Cái gì được xếp chồng | Khi nào lấy ra |
| :--- | :--- | :--- |
| Ctrl+Z | Các thao tác đã làm | Khi hủy thao tác |
| Nút lùi của trình duyệt | Các trang đã xem | Khi bấm lùi |
| Điện thoại | Các màn hình đã mở | Khi vuốt quay lại |
| Java | Các phương thức đang chạy dở | Khi phương thức kết thúc |
| Trình biên dịch | Các dấu `{` đang mở | Khi gặp dấu `}` |

---

## 2. Dùng ngăn xếp trong Java

### 2.1. Khai báo bằng Deque, tạo bằng ArrayDeque

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Main {
    public static void main(String[] args) {
        Deque<String> stack = new ArrayDeque<>();
        stack.push("type text");
        stack.push("bold");
        stack.push("change color");
        System.out.println(stack);                 // đỉnh in ra đầu tiên

        System.out.println("peek: " + stack.peek());
        System.out.println("pop:  " + stack.pop());
        System.out.println("pop:  " + stack.pop());
        System.out.println(stack + " size " + stack.size());
    }
}
```

**Kết quả:**

```text
[change color, bold, type text]
peek: change color
pop:  change color
pop:  bold
[type text] size 1
```

`Deque` là hàng đợi hai đầu, sẽ học ở [bài 6](./06-queue-and-deque.md). Khi chỉ dùng `push`, `pop`, `peek` thì nó là một ngăn xếp hoàn chỉnh. Tài liệu chính thức của Java cũng khuyên dùng cách này.

### 2.2. Khi ngăn xếp rỗng

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.NoSuchElementException;

public class Main {
    public static void main(String[] args) {
        Deque<String> stack = new ArrayDeque<>();
        System.out.println(stack.peek());
        System.out.println(stack.poll());
        try {
            stack.pop();
        } catch (NoSuchElementException e) {
            System.out.println("NoSuchElementException");
        }
    }
}
```

**Kết quả:**

```text
null
null
NoSuchElementException
```

| Phương thức | Khi rỗng |
| :--- | :--- |
| `pop()` | Ném `NoSuchElementException` |
| `poll()` | Trả về `null` |
| `peek()` | Trả về `null` |

Cách an toàn nhất là hỏi trước: `if (!stack.isEmpty())`. Mẫu vòng lặp lấy hết phần tử:

```java
while (!stack.isEmpty()) {
    String top = stack.pop();
    // xử lý top
}
```

---

## 3. Vì sao không nên dùng lớp Stack?

Java có sẵn lớp `java.util.Stack` từ phiên bản 1.0. Nó chạy đúng, nhưng có ba vấn đề.

### 3.1. Nó cho phép phá luật

`Stack` **kế thừa** `Vector`, nên nó có đủ mọi phương thức của một danh sách, kể cả những thứ ngăn xếp không được phép có:

```java
import java.util.Stack;

public class Main {
    public static void main(String[] args) {
        Stack<String> stack = new Stack<>();
        stack.push("A");
        stack.push("B");
        stack.push("C");

        stack.add(0, "sneaky");          // nhét vào đáy
        stack.remove(2);                 // rút chiếc đĩa ở giữa
        System.out.println(stack);
        System.out.println(stack.get(1)); // xem thẳng ở giữa
    }
}
```

**Kết quả:**

```text
[sneaky, A, C]
A
```

![Lớp Stack kế thừa Vector nên ai cũng rút được chiếc đĩa ở giữa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/05-broken-stack.png)

Đây là ví dụ kinh điển về **kế thừa sai chỗ**: ngăn xếp **không phải là một** danh sách, nó chỉ nên **có một** danh sách bên trong. Chính là bài học ở [bài kế thừa, mục 11](../oop/03-inheritance.md#11-khi-nào-không-nên-dùng-kế-thừa).

> [!NOTE]
> `ArrayDeque` cũng không hoàn toàn kín: qua kiểu `Deque` bạn vẫn gọi được `addLast` để thêm vào đáy. Nhưng nó không cho truy cập theo vị trí. Muốn kín hẳn thì tự viết một lớp bọc bên ngoài, như ở [mục 4](#4-tự-viết-ngăn-xếp).

### 3.2. Duyệt theo thứ tự ngược đời

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Stack;

public class Main {
    public static void main(String[] args) {
        Stack<Integer> old = new Stack<>();
        Deque<Integer> modern = new ArrayDeque<>();
        for (int i = 1; i <= 3; i++) {
            old.push(i);
            modern.push(i);
        }

        System.out.print("Stack:      ");
        for (int x : old) {
            System.out.print(x + " ");
        }
        System.out.print("\nArrayDeque: ");
        for (int x : modern) {
            System.out.print(x + " ");
        }
        System.out.println("\npop both:   " + old.pop() + " " + modern.pop());
    }
}
```

**Kết quả:**

```text
Stack:      1 2 3 
ArrayDeque: 3 2 1 
pop both:   3 3
```

`Stack` duyệt từ **đáy lên đỉnh**, ngược với thứ tự lấy ra. `ArrayDeque` duyệt từ **đỉnh xuống đáy**, đúng thứ tự lấy ra. Khi đổi code cũ từ `Stack` sang `ArrayDeque`, đây là điểm phải kiểm tra lại.

### 3.3. Chậm hơn vì luôn khóa

Mọi thao tác của `Stack` đều `synchronized`, dù chỉ có một luồng. Đo 5 triệu lượt `push` và 5 triệu lượt `pop` trên máy của mình:

| Lớp | Thời gian |
| :--- | ---: |
| `Stack` | Khoảng 300 mili giây |
| `ArrayDeque` | Khoảng 100 mili giây |

**Bảng đổi từ `Stack` sang `ArrayDeque`:**

| | `Stack` | `ArrayDeque` |
| :--- | :--- | :--- |
| Tạo | `new Stack<>()` | `new ArrayDeque<>()`, khai báo kiểu `Deque` |
| `push`, `pop` | Như nhau | Như nhau |
| `peek()` khi rỗng | Ném `EmptyStackException` | Trả về `null` |
| `pop()` khi rỗng | Ném `EmptyStackException` | Ném `NoSuchElementException` |
| Kiểm tra rỗng | `empty()` hoặc `isEmpty()` | `isEmpty()` |
| Chứa `null` | Được | Không |
| Duyệt | Đáy lên đỉnh | Đỉnh xuống đáy |

---

## 4. Tự viết ngăn xếp

### 4.1. Bằng mảng

Đỉnh nằm ở **cuối** mảng, vì thêm và xóa ở cuối không phải dời ai:

```java
import java.util.Arrays;
import java.util.NoSuchElementException;

class MyStack<E> {
    private Object[] data = new Object[4];
    private int size = 0;                      // cũng là vị trí trống kế tiếp

    void push(E item) {
        if (size == data.length) {
            data = Arrays.copyOf(data, size * 2);
        }
        data[size++] = item;
    }

    @SuppressWarnings("unchecked")
    E pop() {
        if (size == 0) {
            throw new NoSuchElementException("Stack is empty");
        }
        E top = (E) data[--size];
        data[size] = null;                     // bỏ tham chiếu để bộ nhớ được dọn
        return top;
    }

    @SuppressWarnings("unchecked")
    E peek() {
        return size == 0 ? null : (E) data[size - 1];
    }

    boolean isEmpty() {
        return size == 0;
    }
}

public class Main {
    public static void main(String[] args) {
        MyStack<Integer> s = new MyStack<>();
        for (int i = 1; i <= 5; i++) {
            s.push(i * 10);
        }
        System.out.println("peek " + s.peek());
        while (!s.isEmpty()) {
            System.out.print(s.pop() + " ");
        }
        System.out.println();
        try {
            s.pop();
        } catch (NoSuchElementException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
peek 50
50 40 30 20 10 
Stack is empty
```

![Mảng nằm ngang, đỉnh ở cuối, push ghi vào ô trống kế tiếp, pop lùi size một bước](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/05-array-inside.png)

Lớp này chỉ có bốn phương thức. Người dùng **không có cách nào** rút phần tử ở giữa, khác hẳn lớp `Stack` của Java.

### 4.2. Bằng nút

Đỉnh là nút **đầu**, mỗi nút chỉ xuống nút bên dưới:

```java
class LinkedStack<E> {
    private static class Node<E> {
        final E item;
        final Node<E> below;

        Node(E item, Node<E> below) {
            this.item = item;
            this.below = below;
        }
    }

    private Node<E> top;

    void push(E item) {
        top = new Node<>(item, top);           // nút mới nằm trên đỉnh cũ
    }

    E pop() {
        if (top == null) {
            throw new java.util.NoSuchElementException("Stack is empty");
        }
        E item = top.item;
        top = top.below;                       // nút bên dưới thành đỉnh
        return item;
    }
}

public class Main {
    public static void main(String[] args) {
        LinkedStack<String> s = new LinkedStack<>();
        s.push("A");
        s.push("B");
        System.out.println(s.pop() + " " + s.pop());
    }
}
```

**Kết quả:**

```text
B A
```

Cả hai cách đều `O(1)`. Bản dùng mảng thường nhanh hơn và tốn ít bộ nhớ hơn, với cùng lý do đã nói ở [bài LinkedList, mục 5.4](./04-linked-list.md#54-vì-sao-cùng-on-mà-chênh-nhau-nhiều-vậy).

---

## 5. Call stack: ngăn xếp có sẵn trong mọi chương trình

### 5.1. Phương thức gọi phương thức

Khi `main` gọi `a`, rồi `a` gọi `b`, Java phải nhớ "xong `b` thì quay lại `a` ở đâu". Nó xếp các phương thức đang chạy dở thành một ngăn xếp, gọi là **call stack**:

```java
public class Main {
    static void a() {
        System.out.println("a starts");
        b();
        System.out.println("a ends");
    }

    static void b() {
        System.out.println("  b starts");
        System.out.println("  b ends");
    }

    public static void main(String[] args) {
        System.out.println("main starts");
        a();
        System.out.println("main ends");
    }
}
```

**Kết quả:**

```text
main starts
a starts
  b starts
  b ends
a ends
main ends
```

![Call stack lần lượt có main, rồi a, rồi b, b xong trước, rồi a, rồi main](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/05-call-stack.png)

Gọi phương thức là `push`, phương thức kết thúc là `pop`. `b` được gọi sau cùng nên kết thúc đầu tiên. Khi chương trình gặp lỗi, danh sách `at Main.b`, `at Main.a`, `at Main.main` bạn thấy chính là call stack được in từ đỉnh xuống đáy. Phần bộ nhớ của nó đã học ở [bài lớp và đối tượng, mục 4.2](../oop/01-class-and-object.md#42-stack-nơi-các-phương-thức-chạy).

### 5.2. Tràn ngăn xếp

**Đệ quy** là phương thức tự gọi lại chính nó. Mỗi lần gọi là một lần `push`. Quên điều kiện dừng thì cứ `push` mãi cho tới khi hết chỗ:

```java
public class Main {
    static int sum(int n) {
        if (n == 0) {
            return 0;                      // điều kiện dừng
        }
        return n + sum(n - 1);
    }

    static int broken(int n) {
        return n + broken(n - 1);          // quên điều kiện dừng
    }

    public static void main(String[] args) {
        System.out.println(sum(5));
        try {
            broken(5);
        } catch (StackOverflowError e) {
            System.out.println("StackOverflowError");
        }
    }
}
```

**Kết quả:**

```text
15
StackOverflowError
```

![sum(3) gọi sum(2) cho tới sum(0) rồi cộng dần khi quay về, còn broken gọi mãi không dừng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/05-recursion.png)

Với cấu hình mặc định trên máy của mình, một phương thức đơn giản gọi lồng được khoảng 18 nghìn lần thì tràn. Vì vậy, đệ quy **đúng** nhưng quá sâu, ví dụ `sum(1_000_000)`, cũng gặp lỗi này.

### 5.3. Đổi đệ quy thành ngăn xếp tự quản

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Khi đệ quy có thể rất sâu, ta tự giữ một ngăn xếp trên heap, nơi rộng hơn nhiều. Ví dụ tính tổng dung lượng của một cây thư mục:

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.List;

record Folder(String name, int size, List<Folder> children) { }

public class Main {
    static int totalSize(Folder root) {
        int total = 0;
        Deque<Folder> todo = new ArrayDeque<>();   // những thư mục còn phải xem
        todo.push(root);
        while (!todo.isEmpty()) {
            Folder f = todo.pop();
            System.out.println("visit " + f.name());
            total += f.size();
            for (Folder child : f.children()) {
                todo.push(child);
            }
        }
        return total;
    }

    public static void main(String[] args) {
        Folder photos = new Folder("photos", 300, List.of());
        Folder java = new Folder("java", 20, List.of());
        Folder docs = new Folder("docs", 50, List.of(java));
        Folder root = new Folder("root", 1, List.of(photos, docs));
        System.out.println("total " + totalSize(root));
    }
}
```

**Kết quả:**

```text
visit root
visit docs
visit java
visit photos
total 371
```

Cách đi này gọi là **duyệt theo chiều sâu** (DFS): đi hết một nhánh rồi mới sang nhánh khác. Thay ngăn xếp bằng hàng đợi thì thành duyệt theo chiều rộng, học ở [bài 6](./06-queue-and-deque.md#64-đường-ngắn-nhất-trong-mê-cung).

---

## 6. Năm bài toán kinh điển

### 6.1. Đảo ngược chuỗi

**Ý tưởng:** xếp hết các chữ vào rồi lấy ra. Vào sau ra trước nên tự nhiên bị đảo.

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Main {
    static String reverse(String s) {
        Deque<Character> stack = new ArrayDeque<>();
        for (char c : s.toCharArray()) {
            stack.push(c);
        }
        StringBuilder sb = new StringBuilder();
        while (!stack.isEmpty()) {
            sb.append(stack.pop());
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(reverse("stack"));
    }
}
```

**Kết quả:**

```text
kcats
```

Trong thực tế dùng `new StringBuilder(s).reverse()`. Bài này chỉ để thấy bản chất của LIFO.

### 6.2. Dấu ngoặc hợp lệ

**Đề:** `{[()]}` hợp lệ, `(]` và `(()` thì không. Kiểm tra một chuỗi ngoặc.

**Ý tưởng:** gặp ngoặc **mở** thì cất vào ngăn xếp. Gặp ngoặc **đóng** thì nó phải khớp với ngoặc mở **gần nhất**, tức là phần tử ở đỉnh.

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Map;

public class Main {
    static boolean isValid(String s) {
        Map<Character, Character> pairs = Map.of(')', '(', ']', '[', '}', '{');
        Deque<Character> open = new ArrayDeque<>();
        for (char c : s.toCharArray()) {
            if (pairs.containsValue(c)) {
                open.push(c);                                  // ngoặc mở
            } else if (pairs.containsKey(c)) {
                if (open.isEmpty() || open.pop() != pairs.get(c)) {
                    return false;                              // không có gì để khớp, hoặc khớp sai
                }
            }
        }
        return open.isEmpty();                                 // còn ngoặc mở chưa đóng là sai
    }

    public static void main(String[] args) {
        for (String s : new String[]{"{[()]}", "(]", "(()", "())", "a[i] + f(x)"}) {
            System.out.println(s + " -> " + isValid(s));
        }
    }
}
```

**Kết quả:**

```text
{[()]} -> true
(] -> false
(() -> false
()) -> false
a[i] + f(x) -> true
```

![Đi qua chuỗi ngoặc: ngoặc mở được đặt lên chồng, ngoặc đóng phải khớp với ngoặc trên đỉnh](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/05-brackets.png)

Có **ba** cách sai, và người mới thường quên một trong hai trường hợp sau:

| Chuỗi | Sai ở đâu | Dòng nào bắt được |
| :--- | :--- | :--- |
| `(]` | Khớp sai loại | `open.pop() != pairs.get(c)` |
| `())` | Đóng thừa | `open.isEmpty()` trong vòng lặp |
| `(()` | Mở thừa | `return open.isEmpty()` ở cuối |

> [!NOTE]
> `open.pop() != pairs.get(c)` so hai `Character` bằng `!=`. Ở đây an toàn vì Java dùng lại sẵn các `Character` có mã tới 127, và mọi dấu ngoặc đều nằm trong khoảng đó. Trong các trường hợp khác hãy dùng `equals`.

### 6.3. Tính biểu thức hậu tố

Con người viết `(3 + 4) * 2`. Máy thích dạng **hậu tố**, viết phép tính **sau** hai số: `3 4 + 2 *`. Dạng này không cần dấu ngoặc.

**Ý tưởng:** gặp số thì cất. Gặp phép tính thì lấy hai số trên đỉnh ra tính, rồi cất kết quả lại.

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Main {
    static int evaluate(String expression) {
        Deque<Integer> stack = new ArrayDeque<>();
        for (String token : expression.split(" ")) {
            switch (token) {
                case "+", "-", "*", "/" -> {
                    int right = stack.pop();        // lấy ra trước là số bên PHẢI
                    int left = stack.pop();
                    stack.push(switch (token) {
                        case "+" -> left + right;
                        case "-" -> left - right;
                        case "*" -> left * right;
                        default -> left / right;
                    });
                }
                default -> stack.push(Integer.parseInt(token));
            }
        }
        return stack.pop();
    }

    public static void main(String[] args) {
        System.out.println(evaluate("3 4 + 2 *"));
        System.out.println(evaluate("10 4 -"));
    }
}
```

**Kết quả:**

```text
14
6
```

![Tính 3 4 + 2 *: xếp 3 và 4, cộng thành 7, xếp 2, nhân thành 14](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/05-postfix.png)

Chỗ dễ sai nhất: số lấy ra **trước** là số **bên phải**. Nhầm thì `10 4 -` ra -6 thay vì 6. Bytecode của Java cũng tính theo đúng cách này, bạn đã thấy ở phần ngăn xếp toán hạng của [bài lớp và đối tượng](../oop/01-class-and-object.md#42-stack-nơi-các-phương-thức-chạy).

### 6.4. Ngăn xếp biết số nhỏ nhất

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Đề:** thêm phương thức `min()` trả về số nhỏ nhất đang có, tốc độ `O(1)`.

**Ý tưởng:** giữ thêm một ngăn xếp thứ hai, ghi lại "tính từ đáy tới đây thì nhỏ nhất là bao nhiêu".

```java
import java.util.ArrayDeque;
import java.util.Deque;

class MinStack {
    private final Deque<Integer> values = new ArrayDeque<>();
    private final Deque<Integer> mins = new ArrayDeque<>();

    void push(int x) {
        values.push(x);
        mins.push(mins.isEmpty() ? x : Math.min(x, mins.peek()));
    }

    int pop() {
        mins.pop();                       // hai ngăn xếp luôn cao bằng nhau
        return values.pop();
    }

    int min() {
        return mins.peek();
    }
}

public class Main {
    public static void main(String[] args) {
        MinStack s = new MinStack();
        for (int x : new int[]{5, 3, 8, 2}) {
            s.push(x);
            System.out.print(s.min() + " ");
        }
        System.out.println();
        s.pop();                          // bỏ số 2
        System.out.println("min after pop: " + s.min());
    }
}
```

**Kết quả:**

```text
5 3 3 2 
min after pop: 3
```

![Hai ngăn xếp song song: 5, 3, 8, 2 và số nhỏ nhất tới từng tầng là 5, 3, 3, 2](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/05-min-stack.png)

Vì sao không giữ một biến `min` duy nhất? Vì khi số nhỏ nhất bị lấy ra, bạn không biết số nhỏ nhì là gì. Ngăn xếp thứ hai nhớ câu trả lời cho **từng độ cao**.

### 6.5. Phần tử lớn hơn kế tiếp

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Đề:** cho nhiệt độ từng ngày, với mỗi ngày hãy cho biết **bao nhiêu ngày nữa** thì trời nóng hơn.

**Ý tưởng:** ngăn xếp giữ những ngày **còn đang chờ** câu trả lời. Gặp một ngày nóng hơn, nó trả lời luôn cho mọi ngày mát hơn đang nằm trên đỉnh.

```java
import java.util.ArrayDeque;
import java.util.Arrays;
import java.util.Deque;

public class Main {
    static int[] daysUntilWarmer(int[] temps) {
        int[] answer = new int[temps.length];
        Deque<Integer> waiting = new ArrayDeque<>();      // cất VỊ TRÍ, không cất nhiệt độ
        for (int today = 0; today < temps.length; today++) {
            while (!waiting.isEmpty() && temps[today] > temps[waiting.peek()]) {
                int day = waiting.pop();
                answer[day] = today - day;
            }
            waiting.push(today);
        }
        return answer;                                    // ngày không có câu trả lời giữ nguyên 0
    }

    public static void main(String[] args) {
        int[] temps = {30, 28, 27, 29, 33, 31};
        System.out.println(Arrays.toString(daysUntilWarmer(temps)));
    }
}
```

**Kết quả:**

```text
[4, 2, 1, 1, 0, 0]
```

![Ngày 29 độ trả lời cho hai ngày 27 và 28 độ, ngày 33 độ trả lời cho ngày 29 và 30 độ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/05-next-warmer.png)

Trông có hai vòng lặp lồng nhau, nhưng tốc độ là `O(n)`: mỗi ngày chỉ được `push` một lần và `pop` nhiều nhất một lần. Kỹ thuật này gọi là **ngăn xếp đơn điệu** (monotonic stack), rất hay gặp ở vòng phỏng vấn thuật toán.

---

## 7. Ví dụ tổng hợp: hoàn tác và làm lại

**Yêu cầu:**

- Trình soạn thảo gõ thêm chữ và xóa chữ ở cuối.
- `undo` hủy thao tác gần nhất, bấm được nhiều lần.
- `redo` làm lại thao tác vừa hủy.
- Sau khi `undo` mà gõ chữ mới thì **không** `redo` được nữa, giống mọi phần mềm thật.
- Chỉ nhớ tối đa một số thao tác, thao tác cũ nhất bị quên.

**Ý tưởng:** hai ngăn xếp. `undo` chuyển một thao tác từ chồng này sang chồng kia, `redo` chuyển ngược lại.

```java
import java.util.ArrayDeque;
import java.util.Deque;

interface Command {
    void run(StringBuilder text);

    void revert(StringBuilder text);
}

record Append(String s) implements Command {
    @Override
    public void run(StringBuilder text) {
        text.append(s);
    }

    @Override
    public void revert(StringBuilder text) {
        text.setLength(text.length() - s.length());
    }
}

record DeleteLast(String removed) implements Command {      // nhớ chữ đã xóa để trả lại được
    @Override
    public void run(StringBuilder text) {
        text.setLength(text.length() - removed.length());
    }

    @Override
    public void revert(StringBuilder text) {
        text.append(removed);
    }
}

class Editor {
    private static final int LIMIT = 100;
    private final StringBuilder text = new StringBuilder();
    private final Deque<Command> undoStack = new ArrayDeque<>();
    private final Deque<Command> redoStack = new ArrayDeque<>();

    void type(String s) {
        execute(new Append(s));
    }

    void delete(int count) {
        int from = Math.max(0, text.length() - count);
        execute(new DeleteLast(text.substring(from)));
    }

    private void execute(Command c) {
        c.run(text);
        undoStack.push(c);
        redoStack.clear();                       // có thao tác mới thì hết đường làm lại
        if (undoStack.size() > LIMIT) {
            undoStack.removeLast();              // quên thao tác cũ nhất, ở đáy
        }
    }

    boolean undo() {
        if (undoStack.isEmpty()) {
            return false;
        }
        Command c = undoStack.pop();
        c.revert(text);
        redoStack.push(c);
        return true;
    }

    boolean redo() {
        if (redoStack.isEmpty()) {
            return false;
        }
        Command c = redoStack.pop();
        c.run(text);
        undoStack.push(c);
        return true;
    }

    void print(String action) {
        System.out.printf("%-12s \"%s\"  undo:%d redo:%d%n", action, text, undoStack.size(), redoStack.size());
    }
}

public class Main {
    public static void main(String[] args) {
        Editor e = new Editor();
        e.type("Hello");
        e.type(" world");
        e.print("type x2");
        e.delete(3);
        e.print("delete 3");
        e.undo();
        e.print("undo");
        e.undo();
        e.print("undo");
        e.redo();
        e.print("redo");
        e.undo();
        e.type(" Java");
        e.print("undo, type");
        System.out.println("redo possible: " + e.redo());
    }
}
```

**Kết quả:**

```text
type x2      "Hello world"  undo:2 redo:0
delete 3     "Hello wo"  undo:3 redo:0
undo         "Hello world"  undo:2 redo:1
undo         "Hello"  undo:1 redo:2
redo         "Hello world"  undo:2 redo:1
undo, type   "Hello Java"  undo:2 redo:0
redo possible: false
```

![Undo chuyển thao tác từ chồng undo sang chồng redo, redo chuyển ngược lại, gõ mới thì chồng redo bị xóa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/collections/05-undo-redo.png)

**Nhìn lại:**

- Mỗi thao tác là một đối tượng biết **làm** và **làm ngược lại**. Thêm loại thao tác mới (tô đậm, đổi màu) chỉ cần thêm một lớp, không sửa `Editor`. Đây là [đa hình](../oop/06-polymorphism.md) và cũng là mẫu thiết kế **Command**.
- `DeleteLast` phải **nhớ chữ đã xóa**. Không nhớ thì không cách nào hoàn tác.
- `removeLast()` lấy phần tử ở **đáy** ngăn xếp. Đây là lý do chọn `Deque`: đa số lúc dùng như ngăn xếp, nhưng khi cần vẫn chạm được đầu kia.

**Tự thử thêm:** gộp nhiều lần gõ liên tiếp thành một bước hoàn tác, và thêm thao tác viết hoa toàn bộ.

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. push hay add?

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Main {
    public static void main(String[] args) {
        Deque<String> s = new ArrayDeque<>();
        s.push("A");
        s.add("B");
        s.push("C");
        System.out.println(s.pop() + s.pop() + s.pop());
    }
}
```

**Kết quả:**

```text
CAB
```

`push` thêm vào **đầu** (đỉnh), còn `add` thêm vào **cuối** (đáy). Trộn hai cách thì `B` nằm dưới đáy. Đã dùng làm ngăn xếp thì chỉ gọi `push`, `pop`, `peek`.

### 8.2. Vòng lặp tự rút ngắn

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        Deque<Integer> s = new ArrayDeque<>(List.of(1, 2, 3, 4));
        for (int i = 0; i < s.size(); i++) {
            System.out.print(s.pop() + " ");
        }
        System.out.println("| left " + s);
    }
}
```

**Kết quả:**

```text
1 2 | left [3, 4]
```

`i` tăng mà `s.size()` giảm, hai bên gặp nhau ở giữa đường. Hãy dùng `while (!s.isEmpty())`.

Thêm một điều đáng để ý: tạo từ `List.of(1, 2, 3, 4)` thì **1** ở đỉnh, vì các phần tử được thêm lần lượt vào cuối.

### 8.3. Bỏ null vào ArrayDeque

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Stack;

public class Main {
    public static void main(String[] args) {
        Stack<String> old = new Stack<>();
        old.push(null);
        System.out.println("Stack size " + old.size());

        Deque<String> modern = new ArrayDeque<>();
        try {
            modern.push(null);
        } catch (NullPointerException e) {
            System.out.println("ArrayDeque refuses null");
        }
    }
}
```

**Kết quả:**

```text
Stack size 1
ArrayDeque refuses null
```

`ArrayDeque` cấm `null` vì `peek()` và `poll()` dùng `null` để báo "rỗng".

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Dùng `new Stack<>()` trong code mới | Chậm hơn, phá được luật. Dùng `ArrayDeque` |
| 2 | `pop()` khi rỗng | `NoSuchElementException`. Kiểm tra `isEmpty()` |
| 3 | Trộn `push` với `add` hoặc `offer` | Phần tử nằm ở hai đầu khác nhau |
| 4 | `for (int i = 0; i < s.size(); i++) s.pop()` | Chỉ lấy ra một nửa. Dùng `while` |
| 5 | Bài ngoặc: quên kiểm tra rỗng ở cuối | `(()` bị coi là hợp lệ |
| 6 | Bài ngoặc: `pop` mà không kiểm tra rỗng | `())` làm chương trình lỗi |
| 7 | Tính hậu tố: nhầm số trái với số phải | Sai ở phép trừ và chia |
| 8 | Đệ quy thiếu điều kiện dừng | `StackOverflowError` |
| 9 | Đệ quy đúng nhưng quá sâu | Cũng tràn. Đổi sang vòng lặp với ngăn xếp tự quản |
| 10 | Quên xóa chồng redo khi có thao tác mới | Làm lại ra kết quả vô lý |
| 11 | Đổi `Stack` sang `ArrayDeque` mà không kiểm tra chỗ duyệt | Thứ tự duyệt bị ngược |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Ngăn xếp: chỉ thêm và lấy ở **đỉnh**, **vào sau ra trước** (LIFO).
> - Ba thao tác `push`, `pop`, `peek`, đều `O(1)`.
> - Trong Java: `Deque<E> stack = new ArrayDeque<>();`.
> - Đừng dùng lớp `Stack`: kế thừa `Vector` nên phá được luật, duyệt ngược, và luôn khóa.
> - `pop()` khi rỗng thì ném lỗi, `peek()` khi rỗng trả về `null`.
> - Lấy hết phần tử bằng `while (!stack.isEmpty())`.
> - **Call stack** nhớ các phương thức đang chạy dở. Đệ quy quá sâu gây `StackOverflowError`.
> - Dấu hiệu bài ngăn xếp: "gần nhất", "lồng nhau", "quay lại".
> - Hoàn tác và làm lại: **hai ngăn xếp**, có thao tác mới thì xóa chồng làm lại.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Theo dõi ngăn xếp bằng tay

Vẽ ngăn xếp sau mỗi dòng, rồi viết kết quả in ra.

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Main {
    public static void main(String[] args) {
        Deque<Integer> stack = new ArrayDeque<>();
        stack.push(1);
        stack.push(2);
        stack.push(3);
        System.out.println(stack.pop() + " " + stack.peek());
        stack.push(4);
        System.out.println(stack);
        while (!stack.isEmpty()) {
            System.out.print(stack.pop() + " ");
        }
        System.out.println();
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

`pop` lấy ra hẳn, `peek` chỉ nhìn. `ArrayDeque` in từ **đỉnh** xuống đáy.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
3 2
[4, 2, 1]
4 2 1
```

Sau `pop()` đầu tiên, số 3 đã ra khỏi ngăn xếp nên không bao giờ được in lại.

</details>

### 11.2. Vừa: Đường dẫn gọn

Hệ điều hành phải rút gọn đường dẫn: `.` nghĩa là "thư mục này", `..` nghĩa là "lùi ra một cấp". Viết `simplify(String path)`.

**Kết quả cần in ra** cho `/home/./an/../binh/docs/` và `/a/../../b`:

```text
/home/binh/docs
/b
```

<details>
<summary><b>Gợi ý</b></summary>

Cắt theo dấu `/`. Gặp tên thư mục thì đẩy vào, gặp `..` thì lấy ra (nếu còn), gặp `.` hoặc chuỗi rỗng thì bỏ qua. Cuối cùng nối từ **đáy** lên đỉnh.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Main {
    static String simplify(String path) {
        Deque<String> stack = new ArrayDeque<>();
        for (String part : path.split("/")) {
            if (part.isEmpty() || part.equals(".")) {
                continue;
            }
            if (part.equals("..")) {
                stack.pollLast();           // rỗng thì trả về null, không ném lỗi
            } else {
                stack.addLast(part);
            }
        }
        return "/" + String.join("/", stack);
    }

    public static void main(String[] args) {
        System.out.println(simplify("/home/./an/../binh/docs/"));
        System.out.println(simplify("/a/../../b"));
    }
}
```

Ở đây mình dùng đầu **cuối** của `Deque` làm đỉnh (`addLast`, `pollLast`), để khi duyệt thì ra đúng thứ tự từ gốc tới lá, nối thẳng được. Dùng `push` và `pop` cũng được, nhưng lúc nối phải đảo ngược.

</details>

### 11.3. Khó: Giải nén chuỗi

Chuỗi được nén theo quy tắc `số[chữ]`, có thể lồng nhau: `3[ab]` là `ababab`, `2[a2[b]]` là `abbabb`. Viết `decode(String s)`.

**Kết quả cần in ra** cho `3[ab]c`, `2[a2[b]]`, `10[x]`:

```text
abababc
abbabb
xxxxxxxxxx
```

<details>
<summary><b>Gợi ý</b></summary>

Gặp `[` thì cất **việc đang làm dở** (chuỗi đang ghép và số lần lặp) vào hai ngăn xếp, rồi bắt đầu một chuỗi mới. Gặp `]` thì lấy việc cũ ra và nối tiếp. Số có thể có nhiều chữ số.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Main {
    static String decode(String s) {
        Deque<Integer> counts = new ArrayDeque<>();
        Deque<StringBuilder> texts = new ArrayDeque<>();
        StringBuilder current = new StringBuilder();
        int number = 0;

        for (char ch : s.toCharArray()) {
            if (Character.isDigit(ch)) {
                number = number * 10 + (ch - '0');
            } else if (ch == '[') {
                counts.push(number);
                texts.push(current);
                number = 0;
                current = new StringBuilder();
            } else if (ch == ']') {
                String inner = current.toString();
                current = texts.pop().append(inner.repeat(counts.pop()));
            } else {
                current.append(ch);
            }
        }
        return current.toString();
    }

    public static void main(String[] args) {
        System.out.println(decode("3[ab]c"));
        System.out.println(decode("2[a2[b]]"));
        System.out.println(decode("10[x]"));
    }
}
```

Thấy bài có **ngoặc lồng nhau**, hoặc phải "tạm dừng việc này để làm việc kia rồi quay lại", hãy nghĩ ngay tới ngăn xếp.

</details>

---

## 12. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Ngăn xếp hoạt động theo quy tắc nào?</summary>

LIFO: vào sau, ra trước. Chỉ thêm và lấy ra ở một đầu, gọi là đỉnh.

</details>

<details>
<summary><b>Câu 2:</b> <code>push</code>, <code>pop</code>, <code>peek</code> làm gì? Tốc độ?</summary>

`push` đặt lên đỉnh, `pop` lấy phần tử ở đỉnh ra, `peek` chỉ xem. Cả ba đều `O(1)`.

</details>

<details>
<summary><b>Câu 3:</b> Kể ba nơi dùng ngăn xếp trong thực tế.</summary>

Hoàn tác (Ctrl+Z), nút lùi của trình duyệt, call stack của chương trình, kiểm tra dấu ngoặc trong trình biên dịch.

</details>

<details>
<summary><b>Câu 4:</b> Dấu hiệu nào cho biết một bài toán nên dùng ngăn xếp?</summary>

Đề nhắc tới thứ gần nhất, thứ lồng nhau, hoặc cần quay lại bước trước.

</details>

### Trong Java

<details>
<summary><b>Câu 5:</b> Nên khai báo ngăn xếp trong Java thế nào?</summary>

`Deque<E> stack = new ArrayDeque<>();` rồi chỉ dùng `push`, `pop`, `peek`.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao không nên dùng lớp <code>java.util.Stack</code>?</summary>

Nó kế thừa `Vector` nên cho thêm, xóa ở giữa, phá quy tắc của ngăn xếp. Nó còn khóa ở mọi thao tác nên chậm hơn, và duyệt từ đáy lên đỉnh.

</details>

<details>
<summary><b>Câu 7:</b> <code>Stack</code> kế thừa <code>Vector</code> vi phạm điều gì về thiết kế?</summary>

Quan hệ IS-A: ngăn xếp không phải là một danh sách. Đúng ra nên dùng composition, tức là có một danh sách bên trong và chỉ đưa ra các thao tác hợp lệ.

</details>

<details>
<summary><b>Câu 8:</b> <code>pop()</code> và <code>peek()</code> trên <code>ArrayDeque</code> rỗng cho kết quả gì?</summary>

`pop()` ném `NoSuchElementException`. `peek()` trả về `null`.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao <code>ArrayDeque</code> không cho chứa <code>null</code>?</summary>

Vì `peek()` và `poll()` dùng `null` để báo rỗng. Cho phép `null` thì không phân biệt được hai trường hợp.

</details>

<details>
<summary><b>Câu 10:</b> Duyệt bằng for-each, <code>Stack</code> và <code>ArrayDeque</code> cho thứ tự nào?</summary>

`Stack` từ đáy lên đỉnh. `ArrayDeque` từ đỉnh xuống đáy, đúng thứ tự `pop`.

</details>

<details>
<summary><b>Câu 11:</b> <code>push</code> và <code>add</code> trên <code>Deque</code> khác nhau thế nào?</summary>

`push` thêm vào đầu, tức là đỉnh ngăn xếp. `add` thêm vào cuối. Không nên trộn hai cách.

</details>

<details>
<summary><b>Câu 12:</b> Viết vòng lặp lấy hết phần tử của ngăn xếp. Vì sao không dùng <code>i &lt; s.size()</code>?</summary>

`while (!s.isEmpty()) { s.pop(); }`. Vì `size()` giảm dần trong khi `i` tăng nên chỉ lấy ra được một nửa.

</details>

### Bên trong

<details>
<summary><b>Câu 13:</b> Tự viết ngăn xếp bằng mảng thì đỉnh nên ở đầu hay cuối mảng?</summary>

Ở cuối, vì thêm và xóa ở cuối không phải dời phần tử nào. Đặt đỉnh ở đầu thì mỗi lần `push` phải đẩy toàn bộ sang phải, từ O(1) thành O(n).

</details>

<details>
<summary><b>Câu 14:</b> Tự viết bằng danh sách liên kết đơn thì đỉnh ở đâu?</summary>

Ở nút đầu: thêm, xóa nút đầu là `O(1)`. Nếu để ở cuối thì `pop` phải đi tìm nút đứng trước, thành `O(n)`.

</details>

<details>
<summary><b>Câu 15:</b> Trong <code>pop</code> của bản dùng mảng, vì sao gán <code>null</code> cho ô vừa lấy?</summary>

Để mảng không còn giữ tham chiếu tới đối tượng, nhờ đó Garbage Collector dọn được.

</details>

### Call stack

<details>
<summary><b>Câu 16:</b> Call stack là gì?</summary>

Là ngăn xếp Java dùng để nhớ các phương thức đang chạy dở. Gọi phương thức là đặt thêm một khung lên đỉnh, kết thúc thì lấy khung đó ra.

</details>

<details>
<summary><b>Câu 17:</b> Khi nào gặp <code>StackOverflowError</code>?</summary>

Khi các lời gọi lồng nhau quá sâu, thường do đệ quy thiếu điều kiện dừng, hoặc đệ quy đúng nhưng quá nhiều tầng.

</details>

<details>
<summary><b>Câu 18:</b> Đọc stack trace của một lỗi: dòng trên cùng cho biết gì?</summary>

Phương thức đang chạy lúc xảy ra lỗi, tức là đỉnh của call stack. Các dòng dưới là những phương thức đã gọi tới nó.

</details>

<details>
<summary><b>Câu 19:</b> Làm sao tránh tràn khi đệ quy quá sâu?</summary>

Đổi thành vòng lặp và tự giữ một ngăn xếp bằng `ArrayDeque`, vì heap rộng hơn call stack rất nhiều.

</details>

### Bài toán

<details>
<summary><b>Câu 20:</b> Kiểm tra dấu ngoặc hợp lệ bằng ngăn xếp thế nào?</summary>

Gặp ngoặc mở thì `push`. Gặp ngoặc đóng thì `pop` và phải khớp loại. Cuối cùng ngăn xếp phải rỗng.

</details>

<details>
<summary><b>Câu 21:</b> Ba trường hợp sai cần bắt trong bài ngoặc là gì?</summary>

Khớp sai loại như `(]`, đóng thừa như `())` (ngăn xếp rỗng khi cần `pop`), và mở thừa như `(()` (cuối cùng còn phần tử).

</details>

<details>
<summary><b>Câu 22:</b> Bài ngoặc chỉ có một loại <code>()</code> thì có cần ngăn xếp không?</summary>

Không, chỉ cần một biến đếm: gặp mở thì cộng, gặp đóng thì trừ, không bao giờ được âm và cuối cùng phải bằng 0. Nhiều loại ngoặc thì mới cần ngăn xếp.

</details>

<details>
<summary><b>Câu 23:</b> Tính <code>8 2 / 3 -</code> theo cách hậu tố ra bao nhiêu?</summary>

8 / 2 = 4, rồi 4 - 3 = 1. Gặp số thì đẩy vào ngăn xếp, gặp phép tính thì lấy hai số ra. Số lấy ra **trước** là số đứng bên phải của phép tính.

</details>

<details>
<summary><b>Câu 24:</b> Khi tính hậu tố, số lấy ra đầu tiên là số bên trái hay bên phải?</summary>

Bên phải, vì nó được cất sau. Nhầm thì sai ở phép trừ và phép chia.

</details>

<details>
<summary><b>Câu 25:</b> Thiết kế ngăn xếp có <code>min()</code> chạy <code>O(1)</code>?</summary>

Giữ ngăn xếp thứ hai ghi số nhỏ nhất tính từ đáy tới từng tầng. `push`, `pop` làm song song cả hai, `min()` xem đỉnh của ngăn xếp thứ hai.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao một biến <code>min</code> duy nhất là không đủ?</summary>

Khi số nhỏ nhất bị lấy ra thì không biết số nhỏ kế tiếp, phải duyệt lại toàn bộ.

</details>

<details>
<summary><b>Câu 27:</b> Bài "bao nhiêu ngày nữa thì nóng hơn" có hai vòng lặp lồng nhau, vì sao vẫn là <code>O(n)</code>?</summary>

Vì mỗi ngày được `push` đúng một lần và `pop` nhiều nhất một lần, tổng cộng không quá `2n` thao tác.

</details>

### Ứng dụng

<details>
<summary><b>Câu 28:</b> Làm hoàn tác và làm lại cần mấy ngăn xếp? Hoạt động ra sao?</summary>

Hai. Hoàn tác thì lấy thao tác từ chồng undo, làm ngược lại, rồi cất sang chồng redo. Làm lại thì chuyển theo chiều ngược lại.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao phải xóa chồng redo khi có thao tác mới?</summary>

Vì nội dung đã rẽ sang hướng khác, làm lại các thao tác cũ sẽ cho kết quả vô lý.

</details>

<details>
<summary><b>Câu 30:</b> Duyệt theo chiều sâu (DFS) dùng cấu trúc nào? Thay bằng hàng đợi thì sao?</summary>

Dùng ngăn xếp, tự quản hoặc qua đệ quy. Thay bằng hàng đợi thì thành duyệt theo chiều rộng (BFS).

</details>

---

| [« Bài 4: Danh sách liên kết (LinkedList)](./04-linked-list.md) | [Về đầu trang](#bài-5-ngăn-xếp-stack) | [Bài 6: Hàng đợi (Queue và Deque) »](./06-queue-and-deque.md) |
| :--- | :---: | ---: |
