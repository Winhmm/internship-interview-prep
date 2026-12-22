# Bài 9: Tính trừu tượng (Abstraction)

> **Java Core · OOP · Bài 9/9**
>
> Đây là bài về **tính chất**, không phải về cú pháp. [Bài 7](./07-abstract-class.md) đã dạy cách viết abstract class, [bài 8](./08-interface.md) đã dạy cách viết interface. Nhưng biết dùng hai công cụ đó chưa có nghĩa là biết trừu tượng hóa, cũng như biết cầm bút chưa có nghĩa là biết viết văn. Bài này trả lời những câu hỏi khó hơn: **nên giấu cái gì, để lộ cái gì, ở mức nào là đủ**, và cuối bài ghép cả bốn tính chất của OOP lại với nhau.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích trừu tượng theo hai nghĩa: chọn lọc và giấu cách làm
- [x] Nhìn thấy các tầng trừu tượng trong một chương trình thật
- [x] Viết phương thức mà mọi dòng ở cùng một mức trừu tượng
- [x] Phân biệt trừu tượng với đóng gói bằng code, không chỉ bằng định nghĩa
- [x] Biến một đoạn code cụ thể thành trừu tượng qua từng bước
- [x] Nhận ra trừu tượng bị rò rỉ, trừu tượng thiếu và trừu tượng thừa
- [x] Trả lời trọn vẹn câu hỏi "hãy trình bày bốn tính chất của OOP"

**Bản đồ bài học:**

```mermaid
mindmap
  root((Trừu tượng))
    Hai nghĩa
      Chọn lọc
      Giấu cách làm
    Các tầng
      Phương thức
      Lớp
      Interface
      Tầng ứng dụng
    So với đóng gói
      Thấy gì
      Bảo vệ gì
    Cách làm
      Tìm chỗ thay đổi
      Đặt tên theo mục đích
      Đảo chiều phụ thuộc
    Sai lầm
      Rò rỉ
      Thiếu
      Thừa
    Bốn tính chất OOP
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ một câu: **trừu tượng là trả lời "cái gì", hoãn lại "như thế nào"**.
> 2. Khi dạy, cho mỗi người viết ra giấy hướng dẫn "pha một ly mì". Người viết "cho nước sôi vào", người viết "mở vòi, hứng 300 ml nước, bật bếp". Cùng một việc, khác **mức** trừu tượng. Từ đó dẫn vào [mục 2](#2-các-tầng-trừu-tượng).
> 3. Bài này ít cú pháp, nhiều suy nghĩ. Với mỗi ví dụ, hãy tự hỏi *"nếu yêu cầu đổi, tôi phải sửa ở đâu?"* trước khi đọc tiếp.
> 4. [Mục 9](#9-bốn-tính-chất-của-oop-phối-hợp-với-nhau) là phần tổng kết cả chương OOP, rất hợp để ôn ngay trước buổi phỏng vấn.

> [!NOTE]
> **Kiến thức cần có trước:** [Encapsulation](./02-encapsulation.md), [Polymorphism](./06-polymorphism.md), [abstract class](./07-abstract-class.md) và [interface](./08-interface.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ hoàn chỉnh đã được biên dịch và chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Trừu tượng là gì?](#1-trừu-tượng-là-gì)
2. [Các tầng trừu tượng](#2-các-tầng-trừu-tượng)
3. [Mỗi phương thức một mức trừu tượng](#3-mỗi-phương-thức-một-mức-trừu-tượng)
4. [Trừu tượng và đóng gói](#4-trừu-tượng-và-đóng-gói)
5. [Công cụ để trừu tượng hóa trong Java](#5-công-cụ-để-trừu-tượng-hóa-trong-java)
6. [Từ cụ thể tới trừu tượng: làm từng bước](#6-từ-cụ-thể-tới-trừu-tượng-làm-từng-bước)
7. [Khi trừu tượng bị rò rỉ](#7-khi-trừu-tượng-bị-rò-rỉ)
8. [Bao nhiêu trừu tượng là đủ?](#8-bao-nhiêu-trừu-tượng-là-đủ)
9. [Bốn tính chất của OOP phối hợp với nhau](#9-bốn-tính-chất-của-oop-phối-hợp-với-nhau)
10. [Nhìn code, tìm chỗ chưa tốt](#10-nhìn-code-tìm-chỗ-chưa-tốt)
11. [Ví dụ tổng hợp: báo cáo doanh thu](#11-ví-dụ-tổng-hợp-báo-cáo-doanh-thu)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn nhắn cho em trai cách nấu mì gói. Bản thứ nhất: *"Bỏ mì vào tô, chế nước sôi, đậy nắp 3 phút."* Em trai làm được ngay.

Bản thứ hai: *"Đi 4 bước tới kệ, giơ tay phải lên 1 mét rưỡi, dùng ngón cái và ngón trỏ kẹp mép gói mì..."* Mọi chữ đều đúng, nhưng đọc tới dòng thứ năm là em trai bỏ cuộc.

Hai bản nói về **cùng một việc**, chỉ khác **mức độ chi tiết**. Bản đầu dễ dùng vì đã giấu đi những thứ người đọc không cần nghĩ tới. Biết giấu cái gì, để lộ cái gì chính là kỹ năng **trừu tượng hóa**.

![Cùng hướng dẫn pha mì, một bên ghi ba bước dễ hiểu, một bên ghi hai mươi thao tác nhỏ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/09-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Tính trừu tượng (abstraction)** | Giữ điều quan trọng, giấu chi tiết | Bản đồ tàu điện: bỏ hết tên đường |
| **Mô hình hóa** | Chọn ra những thông tin cần cho bài toán | Hồ sơ bệnh án chỉ ghi điều bác sĩ cần |
| **Tầng (layer)** | Mỗi lớp công việc dựa trên lớp bên dưới | Khách gọi món, phục vụ, bếp, kho |
| **Nghiệp vụ (business logic)** | Quy định của bài toán thật | "Đơn trên 500 nghìn được giảm 10%" |
| **Phụ thuộc (dependency)** | Thứ mà lớp này cần có để chạy | Quán cà phê cần nhà cung cấp hạt |
| **Tái cấu trúc (refactor)** | Viết lại cho gọn mà kết quả không đổi | Sắp xếp lại tủ quần áo |
| **Rò rỉ (leaky abstraction)** | Người dùng vẫn phải biết chi tiết bên trong mới dùng đúng | Vòi nước phải đập ba cái mới chảy |
| **Repository** | Nơi lo việc lưu và lấy dữ liệu | Thủ kho |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Đặt tên và tách phương thức cho dễ đọc |
| **Lần hai** | 5, 6, 7, 8, 11 | Trừu tượng hóa từng bước, nhận ra chỗ thừa |
| **Khi ôn phỏng vấn** | 9, 10 | Trình bày trọn vẹn bốn tính chất của OOP |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Trừu tượng là gì?

**Trừu tượng** (abstraction) là **giữ lại điều quan trọng, bỏ qua hoặc giấu đi phần còn lại**, để người dùng chỉ phải nghĩ về thứ họ cần. Trong lập trình, nó có hai nghĩa đi liền nhau.

### 1.1. Nghĩa thứ nhất: chọn lọc khi mô hình hóa

Thế giới thật có vô số chi tiết. Khi viết một lớp, ta chỉ chọn những chi tiết **phục vụ bài toán**.

![Cùng một chiếc xe, phần mềm gửi xe, bán xe và sửa xe giữ lại những thông tin khác nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/09-model.png)

```java
// Phần mềm giữ xe
record ParkedVehicle(String plate, java.time.LocalDateTime enteredAt) { }

// Phần mềm bán xe
record CarForSale(String model, int year, long price) { }

// Phần mềm sửa xe
record RepairJob(String plate, int mileage, String problem) { }
```

Cùng một chiếc xe nhưng ba lớp khác hẳn nhau, và **cả ba đều đúng**. Bản đồ cũng vậy: bản đồ tàu điện bỏ hết tên đường và làm sai cả khoảng cách, nhờ thế mới dễ đọc.

> [!TIP]
> Dấu hiệu chọn lọc chưa tốt: lớp có những thuộc tính "thêm cho đủ" mà không phương thức nào dùng tới. Hãy hỏi *"bỏ thuộc tính này đi thì chức năng nào hỏng?"*. Không có chức năng nào thì bỏ.

### 1.2. Nghĩa thứ hai: giấu cách làm

Đưa ra **việc làm được**, giấu đi **cách thực hiện**. Bạn hưởng lợi từ nó ở mọi dòng code:

| Bạn viết | Bạn nghĩ | Thứ được giấu |
| :--- | :--- | :--- |
| `list.add(x)` | Thêm một phần tử | Mảng bên trong đầy thì tạo mảng lớn hơn và chép sang |
| `map.get(key)` | Tìm theo khóa | Tính mã băm, chọn ngăn, so sánh `equals` |
| `new Student()` | Tạo sinh viên | Cấp phát trên heap, chạy constructor, sau này tự dọn rác |
| `repository.save(user)` | Lưu người dùng | Tạo câu SQL, mở kết nối, gửi qua mạng, đọc kết quả |

### 1.3. Vì sao cần trừu tượng?

Trí nhớ ngắn hạn của con người chỉ giữ được vài thứ cùng lúc, trong khi một phần mềm có hàng nghìn chi tiết. Trừu tượng giúp:

- **Dễ hiểu:** đọc `sendInvoice(order)` là biết chuyện gì xảy ra, không cần đọc 200 dòng bên trong.
- **Dễ thay đổi:** cách làm nằm sau một "tấm màn", đổi nó thì phía trước không biết.
- **Dễ chia việc:** thống nhất "làm được gì" trước, mỗi người lo một phần.
- **Dễ kiểm thử:** thay phần thật bằng phần giả ở phía sau tấm màn.

---

## 2. Các tầng trừu tượng

### 2.1. Tầng này đứng trên tầng kia

Trừu tượng không phải có hoặc không, mà có **nhiều mức**. Mỗi tầng dùng tầng ngay dưới nó và giấu tầng đó khỏi tầng trên:

![Người dùng bấm nút Đặt hàng, bên dưới là controller, service, repository, JDBC, MySQL, mỗi tầng chỉ biết tầng ngay dưới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/09-layers.png)

| Đi lên | Đi xuống |
| :--- | :--- |
| Gần với ngôn ngữ của **người dùng** | Gần với **máy tính** |
| Nói về mục đích: "đặt hàng" | Nói về cách làm: "ghi 4 byte vào vị trí này" |
| Ít chi tiết, dễ hiểu | Nhiều chi tiết, kiểm soát được nhiều hơn |

Người viết `OrderService` không nghĩ về SQL, người viết repository không nghĩ về mạng, và người viết driver MySQL không nghĩ về đơn hàng. Đó là lý do một nhóm vài người xây được một hệ thống phức tạp.

### 2.2. Trừu tượng ở mọi kích cỡ

| Kích cỡ | "Mặt trước" là | Giấu đi |
| :--- | :--- | :--- |
| **Phương thức** | Tên và tham số | Phần thân |
| **Lớp** | Các phương thức `public` | Thuộc tính, phương thức `private` |
| **Interface, abstract class** | Danh sách khả năng | Lớp cụ thể nào đang thực hiện |
| **Tầng** (controller, service, repository) | Các phương thức của service | Database, thư viện, hệ thống bên ngoài |
| **Hệ thống** | API, ví dụ `POST /orders` | Ngôn ngữ, máy chủ, toàn bộ code |

Nhiều người nghĩ trừu tượng chỉ là `abstract` và `interface`. Thật ra **đặt một cái tên tốt cho một phương thức** đã là trừu tượng rồi, và là loại bạn dùng nhiều nhất mỗi ngày.

---

## 3. Mỗi phương thức một mức trừu tượng

### 3.1. Khi các mức lẫn vào nhau

Phương thức dưới đây chạy đúng, nhưng đọc rất mệt:

```java
import java.util.List;

record Item(String name, long price, int quantity) { }

public class Main {
    static void checkout(String email, List<Item> items) {
        int at = email.indexOf('@');
        if (at <= 0 || at == email.length() - 1) {
            throw new IllegalArgumentException("Invalid email");
        }
        long total = 0;
        for (Item item : items) {
            total += item.price() * item.quantity();
        }
        if (total >= 500) {
            total = total - total * 10 / 100;
        }
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < items.size(); i++) {
            if (i > 0) {
                sb.append(", ");
            }
            sb.append(items.get(i).name());
        }
        System.out.println("To " + email + ": " + sb + " = " + total);
    }

    public static void main(String[] args) {
        checkout("an@example.com", List.of(new Item("Pen", 5, 10), new Item("Bag", 500, 1)));
    }
}
```

**Kết quả:**

```text
To an@example.com: Pen, Bag = 495
```

Người đọc phải tự suy ra "à, mấy dòng này là kiểm tra email", "mấy dòng này là tính tiền". Họ đang làm công việc trừu tượng hóa mà người viết đã bỏ qua.

### 3.2. Tách ra cho cùng một mức

![Bên trái trộn lẫn chi tiết thấp với ý nghĩa cao, bên phải mỗi dòng của checkout là một bước](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/09-levels.png)

```java
import java.util.List;
import java.util.stream.Collectors;

record Item(String name, long price, int quantity) {
    long amount() {
        return price * quantity;
    }
}

public class Main {
    private static final long DISCOUNT_FROM = 500;
    private static final int DISCOUNT_PERCENT = 10;

    static void checkout(String email, List<Item> items) {      // đọc như một câu chuyện
        requireValidEmail(email);
        long total = applyDiscount(sumOf(items));
        sendConfirmation(email, items, total);
    }

    private static void requireValidEmail(String email) {
        int at = email.indexOf('@');
        if (at <= 0 || at == email.length() - 1) {
            throw new IllegalArgumentException("Invalid email");
        }
    }

    private static long sumOf(List<Item> items) {
        long total = 0;
        for (Item item : items) {
            total += item.amount();
        }
        return total;
    }

    private static long applyDiscount(long total) {
        return total >= DISCOUNT_FROM ? total - total * DISCOUNT_PERCENT / 100 : total;
    }

    private static void sendConfirmation(String email, List<Item> items, long total) {
        String names = items.stream().map(Item::name).collect(Collectors.joining(", "));
        System.out.println("To " + email + ": " + names + " = " + total);
    }

    public static void main(String[] args) {
        checkout("an@example.com", List.of(new Item("Pen", 5, 10), new Item("Bag", 500, 1)));
    }
}
```

**Kết quả:**

```text
To an@example.com: Pen, Bag = 495
```

Kết quả y hệt, nhưng `checkout` giờ chỉ còn ba dòng, dòng nào cũng nói **làm gì**. Ai cần biết giảm giá thế nào thì mới mở `applyDiscount`. Quy tắc này có tên là **Single Level of Abstraction**: các dòng trong một phương thức nên ở **cùng một mức**.

> [!TIP]
> Dấu hiệu nên tách phương thức: bạn định viết chú thích `// tính tổng tiền` phía trên một khối lệnh. Hãy biến chú thích đó thành **tên phương thức**.

---

## 4. Trừu tượng và đóng gói

### 4.1. Phân biệt

| | Trừu tượng | Đóng gói |
| :--- | :--- | :--- |
| Trả lời | Người dùng **cần thấy gì**? | Làm sao để họ **không chạm vào** phần còn lại? |
| Giấu | Sự phức tạp, cách làm | Dữ liệu bên trong |
| Nếu thiếu | Khó dùng, khó hiểu, khó thay | Dữ liệu bị sửa sai |
| Kiểm tra bằng câu hỏi | Đọc tên phương thức có hiểu ngay không? | Có cách nào làm đối tượng rơi vào trạng thái sai không? |

### 4.2. Có cái này mà thiếu cái kia

Cách tốt nhất để thấy hai khái niệm khác nhau là xem trường hợp chỉ có **một**.

**Đóng gói mà không trừu tượng.** Dữ liệu được bảo vệ kỹ, nhưng người dùng phải biết hết cách pha cà phê:

```java
class CoffeeMachine {
    private int waterTemperature;
    private boolean ground;

    void setWaterTemperature(int celsius) {
        if (celsius < 0 || celsius > 100) {
            throw new IllegalArgumentException("Invalid temperature");
        }
        waterTemperature = celsius;
    }

    void grindBeans() { ground = true; }

    void pour() {
        if (!ground || waterTemperature < 90) {
            throw new IllegalStateException("Not ready");
        }
        System.out.println("Coffee");
    }
}
```

**Trừu tượng mà không đóng gói.** Chỉ cần gọi `makeCoffee()`, rất dễ dùng, nhưng ai cũng phá được:

```java
class CoffeeMachine {
    public int waterTemperature;           // ai cũng sửa được thành 500

    void makeCoffee() { ... }
}
```

**Có cả hai:**

```java
class CoffeeMachine {
    private static final int BREW_TEMPERATURE = 92;
    private int waterTemperature = 25;
    private int beans;

    CoffeeMachine(int beans) {
        this.beans = beans;
    }

    // Mặt trước: đúng một việc người dùng cần
    void makeCoffee() {
        heatWater();
        grindBeans();
        System.out.println("Coffee is ready, beans left: " + beans);
    }

    // Phía sau: được giấu và được bảo vệ
    private void heatWater() {
        waterTemperature = BREW_TEMPERATURE;
    }

    private void grindBeans() {
        if (beans < 10) {
            throw new IllegalStateException("Please add beans");
        }
        beans -= 10;
    }
}

public class Main {
    public static void main(String[] args) {
        CoffeeMachine machine = new CoffeeMachine(25);
        machine.makeCoffee();
        machine.makeCoffee();
        try {
            machine.makeCoffee();
        } catch (IllegalStateException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
Coffee is ready, beans left: 15
Coffee is ready, beans left: 5
Error: Please add beans
```

Để ý lớp cuối không có `abstract` hay `interface` nào, mà vẫn có tính trừu tượng: `makeCoffee()` là một mặt trước đơn giản cho nhiều việc phía sau.

**Câu trả lời ngắn khi phỏng vấn:** *"Trừu tượng là quyết định cho người dùng thấy những gì, giúp dễ dùng. Đóng gói là bảo vệ phần không cho thấy, giúp an toàn. `makeCoffee()` là trừu tượng, còn `private int beans` là đóng gói."*

![Ba chiếc máy pha cà phê: chỉ đóng gói thì khó dùng, chỉ trừu tượng thì dễ hỏng, có cả hai thì vừa dễ dùng vừa an toàn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/09-coffee-machine.png)

---

## 5. Công cụ để trừu tượng hóa trong Java

| Công cụ | Dùng khi | Xem thêm |
| :--- | :--- | :--- |
| Phương thức có tên rõ ràng | Đặt tên cho một nhóm lệnh | [Mục 3](#3-mỗi-phương-thức-một-mức-trừu-tượng) |
| Lớp thường | Gom dữ liệu và việc liên quan sau vài phương thức `public` | [Bài 1](./01-class-and-object.md) |
| **Abstract class** | Các lớp cùng họ, có phần code và trạng thái chung | [Bài 7](./07-abstract-class.md) |
| **Interface** | Chỉ cần cam kết khả năng, có nhiều cách cài đặt | [Bài 8](./08-interface.md) |
| Generics | Cùng cách làm cho nhiều kiểu dữ liệu, như `List<T>` | |
| Package, module | Giấu cả một nhóm lớp, chỉ mở vài lớp `public` | |

Đi từ trên xuống là từ đơn giản tới phức tạp. Hãy dùng **công cụ nhỏ nhất đủ giải quyết vấn đề**: tách được phương thức là xong thì chưa cần tới interface. Bảng so sánh và sơ đồ chọn giữa abstract class và interface nằm ở [bài 7, mục 7](./07-abstract-class.md#7-abstract-class-và-interface).

---

## 6. Từ cụ thể tới trừu tượng: làm từng bước

Trong thực tế, bạn hiếm khi nghĩ ra ngay lớp trừu tượng đúng. Thường là có code chạy được trước, rồi yêu cầu thay đổi, lúc đó mới trừu tượng hóa. Ta đi qua một ví dụ.

### 6.1. Bước 0: code cụ thể, chạy tốt

```java
class SmsClient {
    void sendSms(String phone, String text) {
        System.out.println("SMS to " + phone + ": " + text);
    }
}

class AppointmentService {
    private final SmsClient smsClient = new SmsClient();

    void book(String phone, String time) {
        smsClient.sendSms(phone, "Appointment at " + time);
    }
}
```

Với yêu cầu hiện tại, đoạn code này **hoàn toàn ổn**. Chưa cần trừu tượng gì thêm.

### 6.2. Bước 1: yêu cầu mới tới, tìm chỗ thay đổi

*"Khách lớn tuổi muốn nhận cuộc gọi tự động, khách trẻ muốn nhận qua Zalo."*

Hỏi: **cái gì thay đổi, cái gì giữ nguyên?**

- Giữ nguyên: đặt lịch xong thì báo cho khách giờ hẹn.
- Thay đổi: báo bằng **kênh nào**.

Phần thay đổi chính là phần cần đưa ra sau một lớp trừu tượng.

### 6.3. Bước 2: đặt tên theo mục đích

Đây là bước quyết định. So sánh hai cách:

| Cách đặt | Vấn đề |
| :--- | :--- |
| `interface SmsSender { void sendSms(String phone, String text); }` | Vẫn nói về SMS. Zalo và cuộc gọi không khớp với cái tên này |
| `interface CustomerNotifier { void notify(Customer customer, String message); }` | Nói về **mục đích**: báo cho khách hàng. Kênh nào cũng khớp |

Tham số cũng đổi: từ `String phone` thành `Customer`, vì mỗi kênh cần một thông tin khác nhau, và `AppointmentService` không nên biết kênh nào cần gì.

> [!IMPORTANT]
> Chỉ bọc một lớp trong interface có cùng tên phương thức thì **chưa phải** là trừu tượng hóa, mới là chép lại khai báo. Trừu tượng thật sự xảy ra khi bạn tìm được **ý nghĩa chung** cho mọi cách làm.

### 6.4. Bước 3: đảo chiều phụ thuộc

![Trước: AppointmentService phụ thuộc SmsClient. Sau: cả hai phía cùng phụ thuộc vào CustomerNotifier](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/09-dip.png)

```java
import java.util.Map;

record Customer(String name, String phone, String zaloId) { }

interface CustomerNotifier {
    void notify(Customer customer, String message);
}

class SmsNotifier implements CustomerNotifier {
    @Override
    public void notify(Customer customer, String message) {
        System.out.println("SMS to " + customer.phone() + ": " + message);
    }
}

class ZaloNotifier implements CustomerNotifier {
    @Override
    public void notify(Customer customer, String message) {
        System.out.println("Zalo to " + customer.zaloId() + ": " + message);
    }
}

class PhoneCallNotifier implements CustomerNotifier {
    @Override
    public void notify(Customer customer, String message) {
        System.out.println("Calling " + customer.phone() + ", saying: " + message);
    }
}

class AppointmentService {
    private final CustomerNotifier notifier;

    AppointmentService(CustomerNotifier notifier) {
        this.notifier = notifier;
    }

    void book(Customer customer, String time) {
        notifier.notify(customer, "Appointment at " + time);
    }
}

public class Main {
    public static void main(String[] args) {
        Customer an = new Customer("An", "0901234567", "an.zalo");
        Map<String, CustomerNotifier> channels = Map.of(
                "SMS", new SmsNotifier(),
                "ZALO", new ZaloNotifier(),
                "CALL", new PhoneCallNotifier());

        for (String channel : new String[]{"SMS", "ZALO", "CALL"}) {
            new AppointmentService(channels.get(channel)).book(an, "9:00");
        }
    }
}
```

**Kết quả:**

```text
SMS to 0901234567: Appointment at 9:00
Zalo to an.zalo: Appointment at 9:00
Calling 0901234567, saying: Appointment at 9:00
```

Trước đây `AppointmentService` (nghiệp vụ, mức cao) phụ thuộc vào `SmsClient` (kỹ thuật, mức thấp). Giờ **cả hai cùng phụ thuộc vào `CustomerNotifier`**, và interface đó được đặt theo nhu cầu của nghiệp vụ. Đây là **Dependency Inversion Principle**, chữ **D** trong SOLID: *mức cao không nên phụ thuộc vào mức thấp, cả hai nên phụ thuộc vào trừu tượng*.

### 6.5. Tóm lại quy trình

1. Viết bản cụ thể, chạy được.
2. Khi yêu cầu thay đổi, tách ra **phần giữ nguyên** và **phần thay đổi**.
3. Đặt tên cho phần thay đổi theo **mục đích**, không theo công nghệ.
4. Cho phần giữ nguyên chỉ phụ thuộc vào cái tên đó.

![Bốn bước: viết cụ thể, tìm chỗ thay đổi, đặt tên theo mục đích, đảo chiều phụ thuộc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/09-steps.png)

---

## 7. Khi trừu tượng bị rò rỉ

**Rò rỉ** (leaky abstraction) là khi người dùng vẫn phải biết chi tiết bên trong thì mới dùng đúng được. Rò rỉ qua **khai báo** như trả về `ResultSet` đã có ở [bài 7, mục 10.1](./07-abstract-class.md#101-trừu-tượng-bị-rò-rỉ). Dưới đây là ba kiểu khó thấy hơn.

![Ba kiểu rò rỉ: qua exception, qua thứ tự gọi, và qua hiệu năng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/09-leaks.png)

### 7.1. Rò rỉ qua exception

Tên phương thức nói "tìm người dùng", mà lỗi ném ra lại nói về SQL. Nơi gọi buộc phải biết bên trong dùng database. Cách sửa là **dịch** lỗi sang ngôn ngữ của tầng mình, và giữ lỗi gốc làm nguyên nhân:

```java
import java.sql.SQLException;

class UserStoreException extends RuntimeException {
    UserStoreException(String message, Throwable cause) {
        super(message, cause);                        // giữ lại nguyên nhân gốc
    }
}

class UserStore {
    String findName(int id) {
        try {
            return queryDatabase(id);
        } catch (SQLException e) {
            throw new UserStoreException("Cannot load user " + id, e);
        }
    }

    private String queryDatabase(int id) throws SQLException {
        throw new SQLException("Connection refused");   // giả lập database hỏng
    }
}

public class Main {
    public static void main(String[] args) {
        try {
            new UserStore().findName(7);
        } catch (UserStoreException e) {
            System.out.println(e.getMessage());
            System.out.println("Cause: " + e.getCause().getMessage());
        }
    }
}
```

**Kết quả:**

```text
Cannot load user 7
Cause: Connection refused
```

Spring làm đúng việc này: mọi lỗi SQL được dịch sang họ `DataAccessException`, dù bên dưới là MySQL hay PostgreSQL.

### 7.2. Rò rỉ qua thứ tự gọi

```java
// Người dùng phải biết: open trước, close sau, quên là lỗi
report.open();
report.writeLine("...");
report.close();
```

Nếu phải đọc tài liệu mới biết gọi theo thứ tự nào thì chi tiết đã lộ. Gói cả ba vào một phương thức thì không ai gọi sai được:

```java
import java.util.function.Consumer;

class ReportFile {
    static void write(String name, Consumer<ReportFile> content) {
        ReportFile file = new ReportFile();
        System.out.println("open " + name);
        try {
            content.accept(file);
        } finally {
            System.out.println("close " + name);       // luôn được gọi, kể cả khi có lỗi
        }
    }

    void line(String text) {
        System.out.println("  " + text);
    }
}

public class Main {
    public static void main(String[] args) {
        ReportFile.write("sales.txt", file -> {
            file.line("Coffee 100");
            file.line("Tea 80");
        });
    }
}
```

**Kết quả:**

```text
open sales.txt
  Coffee 100
  Tea 80
close sales.txt
```

**Đọc code:** `write` tự lo mở và đóng. Người dùng chỉ đưa vào **phần nội dung cần ghi**, dưới dạng một đoạn code `file -> { ... }`. `Consumer<ReportFile>` là kiểu dữ liệu cho "một việc cần làm với `ReportFile`", và `accept` nghĩa là "làm việc đó đi". Khối `finally` luôn chạy, nên dù phần nội dung có lỗi thì file vẫn được đóng.

### 7.3. Rò rỉ qua hiệu năng

`List` nói rằng `get(i)` trả về phần tử thứ `i`. Đúng với mọi loại `List`, nhưng tốc độ thì khác xa. Cộng 50.000 số bằng hai cách, đo trên máy của người viết:

| | `for (int i...) list.get(i)` | `for (int n : list)` |
| :--- | ---: | ---: |
| `ArrayList` | khoảng 4 ms | khoảng 3 ms |
| `LinkedList` | **khoảng 1.100 ms** | khoảng 2 ms |

`LinkedList.get(i)` phải đi từ đầu (hoặc cuối) danh sách tới vị trí `i` ở mỗi lần gọi. Interface che được **kết quả**, nhưng không che được **thời gian**. Cách dùng an toàn cho mọi `List` là vòng lặp `for-each`.

> [!NOTE]
> Joel Spolsky, một lập trình viên nổi tiếng, có một nhận xét được gọi là "định luật rò rỉ": mọi trừu tượng đủ phức tạp đều rò rỉ ở mức độ nào đó. Vì vậy dùng JPA vẫn nên biết SQL, dùng `HashMap` vẫn nên biết `hashCode`. Trừu tượng giúp bạn **không phải nghĩ** tới tầng dưới mỗi ngày, chứ không giúp bạn **khỏi phải học** nó.

---

## 8. Bao nhiêu trừu tượng là đủ?

### 8.1. Thiếu và thừa đều có hại

![Quá ít hoặc quá nhiều trừu tượng đều làm code khó hiểu, khó sửa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/09-how-much.png)

| | Thiếu trừu tượng | Thừa trừu tượng |
| :--- | :--- | :--- |
| Biểu hiện | Phương thức 300 dòng, code trùng lặp khắp nơi | Mở 6 file mới tìm ra một dòng thật sự làm việc |
| Hậu quả | Sửa một chỗ, quên chỗ khác | Khó đọc, khó lần theo, chậm khi thêm tính năng |
| Ví dụ | Tính thuế được viết lại ở 5 nơi | `IUserServiceFactoryProvider` cho một lớp duy nhất |

### 8.2. Trừu tượng sai còn tệ hơn trùng lặp

Hai đoạn code giống nhau **hôm nay** chưa chắc cùng một ý nghĩa. Gộp vội thì mỗi lần một bên thay đổi lại phải thêm tham số:

```java
// Ban đầu gộp vì "giống nhau", sau vài tháng:
void print(Document doc, boolean isInvoice, boolean hideHeader, boolean isForManager) {
    if (isInvoice && !hideHeader) { ... }
    else if (isForManager) { ... }
}
```

Những tham số `boolean` như vậy là dấu hiệu hai thứ khác nhau bị ép vào một lớp trừu tượng. Lúc này nên **tách ra lại**: `printInvoice(...)` và `printManagerReport(...)`, chấp nhận vài dòng giống nhau.

### 8.3. Ba câu hỏi trước khi trừu tượng hóa

1. **Có ít nhất hai trường hợp thật** chưa? Chưa phải "sau này có thể cần". Quy tắc thực tế là đợi tới lần lặp lại **thứ ba**.
2. Các trường hợp giống nhau về **ý nghĩa**, hay chỉ tình cờ giống về code? Nếu một bên đổi thì bên kia **có phải đổi theo** không?
3. Đặt được **tên rõ ràng** không? Nếu chỉ nghĩ ra những tên như `Manager`, `Helper`, `Processor`, `Handler` thì có lẽ bạn chưa tìm ra điểm chung thật sự.

**Ngoại lệ:** ở **ranh giới** với thế giới bên ngoài (database, cổng thanh toán, dịch vụ email), tạo interface ngay từ đầu thường đáng giá, vì bạn cần bản giả để test, và những thứ này hay phải đổi nhất.

---

## 9. Bốn tính chất của OOP phối hợp với nhau

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 9.1. Mỗi tính chất lo một việc

![Trừu tượng quyết định mặt trước, đóng gói bảo vệ phía sau, kế thừa chia sẻ phần chung, đa hình cho phép thay thế](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/09-four-pillars.png)

| Tính chất | Một câu | Công cụ | Thiếu nó thì |
| :--- | :--- | :--- | :--- |
| [**Đóng gói**](./02-encapsulation.md) | Bảo vệ dữ liệu, chỉ cho thay đổi qua phương thức | `private`, getter, setter | Dữ liệu bị sửa bừa, không biết ai sửa |
| [**Kế thừa**](./03-inheritance.md) | Lớp con dùng lại và mở rộng lớp cha | `extends` | Chép đi chép lại phần chung |
| [**Đa hình**](./06-polymorphism.md) | Cùng lời gọi, mỗi đối tượng làm một kiểu | `@Override`, interface | Chuỗi `if/else` theo loại khắp nơi |
| **Trừu tượng** | Cho thấy làm được gì, giấu cách làm | `abstract`, `interface`, đặt tên | Người dùng phải hiểu hết bên trong |

### 9.2. Nhìn cả bốn trong một ví dụ

```java
import java.util.List;

abstract class Animal {                               // TRỪU TƯỢNG: "con vật" nói chung
    private final String name;                        // ĐÓNG GÓI: chỉ Animal chạm được
    private int energy = 5;

    protected Animal(String name) {
        this.name = name;
    }

    public abstract String sound();                   // TRỪU TƯỢNG: làm được gì

    public final void play() {
        if (energy == 0) {
            System.out.println(name + " is sleeping");
            return;
        }
        energy = Math.max(0, energy - energyPerPlay());    // ĐÓNG GÓI: không bao giờ âm
        System.out.println(name + " says " + sound() + ", energy " + energy);
    }

    protected int energyPerPlay() {
        return 1;
    }
}

class Cat extends Animal {                            // KẾ THỪA: có sẵn name, energy, play()
    Cat(String name) {
        super(name);
    }

    @Override
    public String sound() {                           // ĐA HÌNH: bản của mèo
        return "Meow";
    }
}

class Puppy extends Animal {
    Puppy(String name) {
        super(name);
    }

    @Override
    public String sound() {
        return "Woof";
    }

    @Override
    protected int energyPerPlay() {
        return 5;                                     // chơi hết mình
    }
}

public class Main {
    public static void main(String[] args) {
        for (Animal a : List.of(new Cat("Mimi"), new Puppy("Rex"))) {
            a.play();                                 // ĐA HÌNH: một lời gọi, hai kết quả
            a.play();
        }
    }
}
```

**Kết quả:**

```text
Mimi says Meow, energy 4
Mimi says Meow, energy 3
Rex says Woof, energy 0
Rex is sleeping
```

**Đọc kết quả:** Mimi chơi hai lần, mỗi lần mất 1 năng lượng: 5 còn 4, rồi còn 3. Rex chơi hết mình mất 5 nên lần đầu đã về 0, lần sau thì ngủ. Vòng lặp gọi đúng một lệnh `a.play()`, không hề hỏi "đây là mèo hay chó". Và không ai bên ngoài sửa được `energy` thành số âm.

### 9.3. Trả lời khi phỏng vấn

Câu "hãy trình bày bốn tính chất của OOP" nên trả lời theo cách **kết nối**, thay vì đọc bốn định nghĩa rời rạc:

> *"Em lấy ví dụ phần thanh toán. **Trừu tượng**: em có interface `PaymentMethod` với phương thức `pay`, nơi dùng chỉ biết là thanh toán được. **Đóng gói**: ví điện tử giữ số dư là `private`, chỉ thay đổi qua `pay` sau khi kiểm tra đủ tiền. **Kế thừa**: các loại thẻ có phần chung như số thẻ và phí nên em đặt ở lớp cha. **Đa hình**: phần xử lý đơn hàng gọi `method.pay(amount)`, đối tượng thật là loại nào thì chạy cách của loại đó. Nhờ vậy thêm một cổng thanh toán mới em chỉ viết thêm một lớp."*

Một ví dụ xuyên suốt cho thấy bạn đã **dùng** chứ không chỉ học thuộc. Bạn có thể xem code đầy đủ ở [bài 6, mục 13](./06-polymorphism.md#13-ví-dụ-tổng-hợp-thanh-toán-đơn-hàng).

---

## 10. Nhìn code, tìm chỗ chưa tốt

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Dạng câu hỏi hay gặp khi phỏng vấn: đưa một đoạn code và hỏi "em thấy có vấn đề gì?". Hãy nghĩ trước khi mở đáp án.

### 10.1. Tên phương thức

```java
interface OrderRepository {
    void insertIntoOrdersTable(Order order);
    List<Order> selectOrdersWhereStatus(String status);
}
```

<details>
<summary><b>Xem đáp án</b></summary>

Tên nói về **cách làm** (bảng, câu lệnh SQL), không nói về mục đích. Lưu ở nơi khác là tên thành sai. Nên đặt là `save(Order order)` và `findByStatus(OrderStatus status)`.

</details>

### 10.2. Getter và setter cho mọi thứ

```java
if (account.getBalance() >= amount) {
    account.setBalance(account.getBalance() - amount);
}
```

<details>
<summary><b>Xem đáp án</b></summary>

`Account` chỉ là cái hộp chứa số, nơi gọi phải tự biết quy tắc rút tiền và viết lại ở mọi chỗ. Thiếu cả trừu tượng lẫn đóng gói. Nên có `account.withdraw(amount)`, quy tắc nằm bên trong.

</details>

### 10.3. Interface giống hệt lớp

```java
interface ExcelExporter {
    void createWorkbook();
    void createSheet(String name);
    void writeCell(int row, int column, String value);
    void saveAsXlsx(String path);
}
```

<details>
<summary><b>Xem đáp án</b></summary>

Có `interface` nhưng không trừu tượng gì cả: từng bước của Excel lộ ra hết. Muốn xuất PDF thì không dùng lại được. Nên là `interface ReportExporter { void export(Report report, Path target); }`, mỗi định dạng tự lo các bước của mình.

</details>

### 10.4. Tham số lạ

```java
List<User> findUsers(String keyword, boolean useCache, int batchSize);
```

<details>
<summary><b>Xem đáp án</b></summary>

`useCache` và `batchSize` là chi tiết bên trong bị lộ ra. Người gọi chỉ muốn tìm người dùng, không nên phải quyết định có dùng cache hay không. Để chúng thành cấu hình của lớp cài đặt.

</details>

### 10.5. Quá nhiều lớp

```java
interface Greeter { String greet(String name); }
abstract class AbstractGreeter implements Greeter { }
class DefaultGreeter extends AbstractGreeter {
    public String greet(String name) { return "Hello " + name; }
}
class GreeterFactory { Greeter create() { return new DefaultGreeter(); } }
```

<details>
<summary><b>Xem đáp án</b></summary>

Thừa trừu tượng. Bốn kiểu dữ liệu cho một dòng ghép chuỗi, và chưa có cách chào thứ hai nào. Một phương thức `static String greet(String name)` là đủ. Khi thật sự có nhiều cách chào thì tách ra sau.

</details>

---

## 11. Ví dụ tổng hợp: báo cáo doanh thu

**Yêu cầu:** cuối ngày gửi báo cáo doanh thu cho quản lý.

- Dữ liệu hiện lấy từ một chuỗi CSV do máy bán hàng xuất ra, sau này lấy từ database.
- Báo cáo gồm tổng tiền và mặt hàng bán chạy nhất.
- Gửi đi bằng kênh nào cũng được.
- Dữ liệu hỏng thì báo lỗi dễ hiểu, không để lộ lỗi kỹ thuật.

**Phân tầng:**

| Mức | Thành phần | Biết về | Không biết về |
| :--- | :--- | :--- | :--- |
| Cao | `DailyReportJob` | Các bước: lấy, tổng hợp, gửi | CSV, cách tính, kênh gửi |
| Giữa | `SalesSummary` | Cách tổng hợp doanh thu | Dữ liệu từ đâu tới |
| Thấp | `CsvSalesSource`, `ConsoleChannel` | Định dạng CSV, cách in ra | Báo cáo dùng để làm gì |

```java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

// ----- Ngôn ngữ của bài toán -----
record Sale(String product, int quantity, long price) {
    long amount() {
        return quantity * price;
    }
}

interface SalesSource {                               // trừu tượng: "nơi có dữ liệu bán hàng"
    List<Sale> salesOfToday();
}

interface ReportChannel {                             // trừu tượng: "cách đưa báo cáo tới người đọc"
    void deliver(String title, String body);
}

class SalesSourceException extends RuntimeException {
    SalesSourceException(String message, Throwable cause) {
        super(message, cause);
    }
}

// ----- Mức giữa: tổng hợp -----
class SalesSummary {
    private final Map<String, Long> amountByProduct = new LinkedHashMap<>();

    SalesSummary(List<Sale> sales) {
        for (Sale s : sales) {
            amountByProduct.merge(s.product(), s.amount(), Long::sum);
        }
    }

    long total() {
        long sum = 0;
        for (long amount : amountByProduct.values()) {
            sum += amount;
        }
        return sum;
    }

    String bestSeller() {
        String best = "none";
        long max = 0;
        for (Map.Entry<String, Long> e : amountByProduct.entrySet()) {
            if (e.getValue() > max) {
                max = e.getValue();
                best = e.getKey();
            }
        }
        return best;
    }
}

// ----- Mức cao: đọc như mô tả công việc -----
class DailyReportJob {
    private final SalesSource source;
    private final ReportChannel channel;

    DailyReportJob(SalesSource source, ReportChannel channel) {
        this.source = source;
        this.channel = channel;
    }

    void run() {
        try {
            SalesSummary summary = new SalesSummary(source.salesOfToday());
            channel.deliver("Daily sales", describe(summary));
        } catch (SalesSourceException e) {
            channel.deliver("Daily sales FAILED", e.getMessage());
        }
    }

    private String describe(SalesSummary summary) {
        return "Total " + summary.total() + ", best seller: " + summary.bestSeller();
    }
}

// ----- Mức thấp: chi tiết kỹ thuật -----
class CsvSalesSource implements SalesSource {
    private final String csv;

    CsvSalesSource(String csv) {
        this.csv = csv;
    }

    @Override
    public List<Sale> salesOfToday() {
        List<Sale> sales = new ArrayList<>();
        int lineNumber = 0;
        for (String line : csv.split("\n")) {
            lineNumber++;
            try {
                sales.add(parse(line));
            } catch (NumberFormatException | ArrayIndexOutOfBoundsException e) {
                throw new SalesSourceException("Bad data at line " + lineNumber, e);   // dịch lỗi
            }
        }
        return sales;
    }

    private Sale parse(String line) {
        String[] parts = line.split(",");
        return new Sale(parts[0], Integer.parseInt(parts[1]), Long.parseLong(parts[2]));
    }
}

class ConsoleChannel implements ReportChannel {
    @Override
    public void deliver(String title, String body) {
        System.out.println("[" + title + "] " + body);
    }
}

public class Main {
    public static void main(String[] args) {
        ReportChannel console = new ConsoleChannel();

        SalesSource csv = new CsvSalesSource("Coffee,10,30\nTea,5,20\nCoffee,2,30");
        new DailyReportJob(csv, console).run();

        SalesSource broken = new CsvSalesSource("Coffee,10,30\nTea,abc,20");
        new DailyReportJob(broken, console).run();

        SalesSource fixed = () -> List.of(new Sale("Cake", 3, 50));      // bản giả khi test
        new DailyReportJob(fixed, console).run();
    }
}
```

**Kết quả:**

```text
[Daily sales] Total 460, best seller: Coffee
[Daily sales FAILED] Bad data at line 2
[Daily sales] Total 150, best seller: Cake
```

![DailyReportJob dùng SalesSource, SalesSummary và ReportChannel, bên dưới là CsvSalesSource và ConsoleChannel](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/oop/09-report-layers.png)

**Trừu tượng thể hiện ở đâu?**

| Ý trong bài | Ở đâu | Mục |
| :--- | :--- | :---: |
| Chọn lọc khi mô hình hóa | `Sale` chỉ có ba thông tin, không có giờ bán hay tên nhân viên | 1.1 |
| Mỗi phương thức một mức | `run()` chỉ gồm lấy, tổng hợp, gửi | 3 |
| Đặt tên theo mục đích | `SalesSource`, không phải `CsvReader` | 6.3 |
| Đảo chiều phụ thuộc | `DailyReportJob` chỉ biết hai interface | 6.4 |
| Không rò rỉ exception | `NumberFormatException` được dịch thành `SalesSourceException` | 7.1 |
| Vừa đủ | `SalesSummary` là lớp thường, vì chỉ có một cách tổng hợp | 8 |

- Chuyển sang database: viết `DatabaseSalesSource implements SalesSource`. `DailyReportJob` và `SalesSummary` không đổi.
- Dòng dữ liệu hỏng cho ra thông báo "Bad data at line 2", người quản lý hiểu được. Lỗi gốc vẫn nằm trong `cause` để lập trình viên tra.
- `SalesSource` chỉ có một phương thức trừu tượng nên bản giả viết được bằng một dòng lambda.

---

## 12. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Nghĩ trừu tượng chỉ là `abstract` và `interface` | Tên phương thức, lớp thường cũng là trừu tượng |
| 2 | Lẫn trừu tượng với đóng gói | Trừu tượng: cho thấy gì. Đóng gói: bảo vệ gì |
| 3 | Một phương thức trộn nghiệp vụ với chi tiết thấp | Khó đọc. Tách để mỗi dòng cùng một mức |
| 4 | Đặt tên theo công nghệ: `MySqlSaver`, `sendSms` ở interface chung | Đổi công nghệ là tên sai. Đặt theo mục đích |
| 5 | Chép nguyên khai báo của lớp thành interface | Chưa trừu tượng được gì. Tìm ý nghĩa chung |
| 6 | Để lộ `SQLException`, `IOException` lên tầng nghiệp vụ | Dịch sang exception của tầng mình, giữ `cause` |
| 7 | Dịch exception mà bỏ mất nguyên nhân gốc | Không tra được lỗi. Luôn truyền `cause` |
| 8 | Bắt người dùng gọi đúng thứ tự `open`, `write`, `close` | Gói lại thành một phương thức |
| 9 | Duyệt `List` bất kỳ bằng `get(i)` | Rất chậm với `LinkedList`. Dùng `for-each` |
| 10 | Trừu tượng hóa khi mới có một trường hợp | Dễ đoán sai. Đợi có trường hợp thật |
| 11 | Gộp hai thứ chỉ tình cờ giống nhau | Mọc ra nhiều tham số `boolean`. Tách ra lại |
| 12 | Tin rằng dùng trừu tượng thì khỏi học tầng dưới | Gặp rò rỉ là không gỡ được |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - **Trừu tượng** có hai nghĩa: **chọn lọc** những gì cần cho bài toán, và **giấu cách làm** sau những gì làm được.
> - Có ở mọi kích cỡ: tên phương thức, lớp, interface, tầng ứng dụng, API. Không chỉ là từ khóa `abstract`.
> - Các dòng trong một phương thức nên ở **cùng một mức** trừu tượng.
> - Trừu tượng quyết định **mặt trước có gì**, đóng gói **bảo vệ phía sau**.
> - Cách làm: tìm **phần thay đổi**, đặt tên theo **mục đích**, cho phần còn lại phụ thuộc vào cái tên đó (Dependency Inversion).
> - **Rò rỉ** xảy ra qua kiểu trả về, exception, thứ tự gọi, và hiệu năng. Exception thì dịch sang ngôn ngữ của tầng mình và giữ `cause`.
> - Thiếu thì trùng lặp, thừa thì khó đọc. **Trừu tượng sai tệ hơn trùng lặp.** Đợi có trường hợp thật rồi mới tách.
> - **Bốn tính chất:** trừu tượng (thấy gì), đóng gói (bảo vệ gì), kế thừa (dùng chung gì), đa hình (thay thế được gì).

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 14.1. Dễ: Đặt lại tên

Bốn tên dưới đây nói về **cách làm**. Hãy đổi sang tên nói về **mục đích**, sao cho sau này đổi cách làm thì tên vẫn đúng.

1. `sendSmtpMail(User u, String text)`
2. `readUsersCsvFile()`
3. `class MySqlOrderSaver`, được dùng làm **kiểu tham số** ở khắp nơi
4. `loopAndSumPrices(List<Item> items)`

<details>
<summary><b>Gợi ý</b></summary>

Che phần bên trong đi, chỉ hỏi: người gọi muốn **có được** điều gì? Câu trả lời chính là cái tên.

</details>

<details>
<summary><b>Lời giải</b></summary>

| Tên cũ | Tên mới | Nhờ vậy |
| :--- | :--- | :--- |
| `sendSmtpMail` | `notify(User u, String text)` | Đổi sang SMS không phải đổi tên |
| `readUsersCsvFile` | `loadUsers()` | Đổi sang database vẫn đúng |
| `MySqlOrderSaver` làm tham số | Interface `OrderRepository`, còn `MySqlOrderRepository` là một lớp cài đặt | Nơi dùng không gắn chặt với MySQL |
| `loopAndSumPrices` | `totalPrice(items)` | Người gọi cần tổng tiền, không cần biết có vòng lặp |

</details>

### 14.2. Vừa: Che đi phần lộn xộn

Hàm `main` dưới đây biết quá nhiều chuyện. Hãy viết lớp `AlarmClock` để `main` chỉ còn ba dòng: đặt giờ, và hai lần báo giờ hiện tại.

```java
int alarmHour = 6;
int alarmMinute = 30;
int now1 = 6 * 60 + 29;
int now2 = 6 * 60 + 30;
System.out.println(now1 >= alarmHour * 60 + alarmMinute ? "Ring!" : "Zzz");
System.out.println(now2 >= alarmHour * 60 + alarmMinute ? "Ring!" : "Zzz");
```

**Kết quả cần in ra:**

```text
Zzz
Ring!
```

<details>
<summary><b>Gợi ý</b></summary>

Người dùng đồng hồ chỉ nghĩ theo "6 giờ 30", không nghĩ theo "390 phút". Phép đổi ra phút nên nằm bên trong, `private`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
class AlarmClock {
    private final int alarmMinutes;

    AlarmClock(int hour, int minute) {
        this.alarmMinutes = toMinutes(hour, minute);
    }

    void tick(int hour, int minute) {
        System.out.println(toMinutes(hour, minute) >= alarmMinutes ? "Ring!" : "Zzz");
    }

    private static int toMinutes(int hour, int minute) {
        return hour * 60 + minute;
    }
}

public class Main {
    public static void main(String[] args) {
        AlarmClock clock = new AlarmClock(6, 30);
        clock.tick(6, 29);
        clock.tick(6, 30);
    }
}
```

`main` giờ đọc được như lời nói thường. Mai đổi cách tính bên trong, ví dụ sang `LocalTime`, `main` không phải sửa chữ nào.

</details>

### 14.3. Khó: Đảo chiều phụ thuộc

Lớp `OrderService` đang tự tạo `EmailSender`, nên muốn thử là phải gửi email thật. Hãy sửa để:

- `OrderService` không biết tin được gửi bằng gì.
- Khi thử, đưa vào một bản giả chỉ ghi lại tin nhắn.

```java
class OrderService {
    private final EmailSender sender = new EmailSender();

    void place(String product) {
        // ... lưu đơn hàng ...
        sender.sendEmail("Ordered " + product);
    }
}
```

**Kết quả cần in ra** khi dùng bản thật, rồi dùng bản giả:

```text
Email: Ordered Book
Recorded: [Ordered Pen]
```

<details>
<summary><b>Gợi ý</b></summary>

Ba bước: đặt ra interface `MessageSender`, cho `OrderService` nhận nó qua constructor, và để `main` quyết định đưa bản nào vào. Interface chỉ có một phương thức nên bản giả viết được bằng `sent::add`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.ArrayList;
import java.util.List;

interface MessageSender {
    void send(String text);
}

class EmailSender implements MessageSender {
    @Override
    public void send(String text) {
        System.out.println("Email: " + text);
    }
}

class OrderService {
    private final MessageSender sender;

    OrderService(MessageSender sender) {
        this.sender = sender;
    }

    void place(String product) {
        sender.send("Ordered " + product);
    }
}

public class Main {
    public static void main(String[] args) {
        new OrderService(new EmailSender()).place("Book");      // chạy thật

        List<String> sent = new ArrayList<>();                  // chạy thử
        new OrderService(sent::add).place("Pen");
        System.out.println("Recorded: " + sent);
    }
}
```

Trước khi sửa, `OrderService` phụ thuộc vào `EmailSender`. Sau khi sửa, cả hai cùng phụ thuộc vào `MessageSender`. Người chọn bản nào là `main`, và trong dự án Spring thì chính Spring làm việc chọn đó.

</details>

---

## 15. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Khái niệm

<details>
<summary><b>Câu 1:</b> Tính trừu tượng là gì?</summary>

Là giữ lại điều quan trọng và giấu đi phần còn lại, để người dùng chỉ cần biết đối tượng làm được gì, không cần biết làm thế nào. Khi mô hình hóa, nó còn có nghĩa là chỉ chọn những đặc điểm cần cho bài toán.

</details>

<details>
<summary><b>Câu 2:</b> Cho ví dụ về trừu tượng trong Java mà không dùng <code>abstract</code> hay <code>interface</code>.</summary>

Phương thức có tên rõ ràng như `applyDiscount(total)`: người đọc biết nó làm gì mà không cần xem phần thân. Lớp `String` cũng vậy, dùng `toUpperCase()` mà không cần biết bên trong lưu ký tự thế nào.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao cùng một chiếc xe mà ba phần mềm có ba lớp khác nhau?</summary>

Vì mỗi bài toán cần những đặc điểm khác nhau: giữ xe cần biển số và giờ vào, bán xe cần đời xe và giá, sửa xe cần số km và tình trạng. Mô hình tốt là mô hình đủ dùng cho bài toán của nó.

</details>

<details>
<summary><b>Câu 4:</b> Trừu tượng mang lại những lợi ích gì?</summary>

Dễ hiểu vì bớt chi tiết phải nhớ, dễ thay đổi cách làm bên trong, dễ chia việc cho nhóm, và dễ kiểm thử bằng bản giả.

</details>

<details>
<summary><b>Câu 5:</b> Tầng trừu tượng là gì? Cho ví dụ trong ứng dụng web.</summary>

Là các mức xếp chồng lên nhau, mỗi tầng dùng tầng dưới và giấu nó khỏi tầng trên. Ví dụ controller nhận request, service xử lý nghiệp vụ, repository lưu dữ liệu, driver nói chuyện với database.

</details>

<details>
<summary><b>Câu 6:</b> Java có những công cụ nào để trừu tượng hóa?</summary>

Phương thức, lớp, abstract class, interface, generics, package và module. Nên dùng công cụ nhỏ nhất đủ giải quyết vấn đề.

</details>

### So với các khái niệm khác

<details>
<summary><b>Câu 7:</b> Trừu tượng khác đóng gói thế nào?</summary>

Trừu tượng quyết định cho người dùng thấy những gì, mục đích là dễ dùng. Đóng gói bảo vệ dữ liệu bên trong, mục đích là an toàn. Ví dụ `makeCoffee()` là trừu tượng, `private int beans` là đóng gói.

</details>

<details>
<summary><b>Câu 8:</b> Có thể có đóng gói mà không có trừu tượng không?</summary>

Có. Một máy pha cà phê có dữ liệu `private` và setter kiểm tra kỹ, nhưng bắt người dùng tự chỉnh nhiệt độ, tự xay, tự rót theo đúng thứ tự: dữ liệu an toàn nhưng người dùng vẫn phải biết hết cách làm.

</details>

<details>
<summary><b>Câu 9:</b> Trừu tượng khác đa hình thế nào?</summary>

Trừu tượng là đưa ra một khái niệm chung và giấu cách làm. Đa hình là khả năng nhiều đối tượng cùng đáp ứng khái niệm đó theo cách riêng khi chạy. Trừu tượng tạo ra kiểu chung, đa hình làm cho kiểu chung đó hoạt động.

</details>

<details>
<summary><b>Câu 10:</b> Abstraction và abstract class có phải là một không?</summary>

Không. Abstraction là tính chất, là cách thiết kế. Abstract class là một công cụ của Java để thể hiện nó, bên cạnh interface, lớp thường và phương thức.

</details>

<details>
<summary><b>Câu 11:</b> Trình bày bốn tính chất của OOP bằng một ví dụ.</summary>

Thanh toán: interface `PaymentMethod` cho biết thanh toán được (trừu tượng), số dư ví là `private` và chỉ đổi qua `pay` (đóng gói), các loại thẻ có phần chung ở lớp cha (kế thừa), gọi `method.pay(amount)` thì mỗi loại chạy cách riêng (đa hình).

</details>

<details>
<summary><b>Câu 12:</b> Trong bốn tính chất, tính chất nào quan trọng nhất?</summary>

Không có đáp án duy nhất, chúng hỗ trợ nhau. Có thể trả lời: đóng gói là nền tảng để dữ liệu đáng tin, còn trừu tượng và đa hình giúp hệ thống dễ thay đổi. Kế thừa nên dùng cẩn thận nhất vì tạo phụ thuộc chặt.

</details>

### Viết code theo mức trừu tượng

<details>
<summary><b>Câu 13:</b> Nguyên tắc Single Level of Abstraction nói gì?</summary>

Các dòng trong một phương thức nên ở cùng một mức. Phương thức cấp cao chỉ gồm các bước có tên rõ ràng, chi tiết nằm ở phương thức cấp thấp hơn.

</details>

<details>
<summary><b>Câu 14:</b> Dấu hiệu nào cho thấy nên tách một phương thức?</summary>

Phải viết chú thích để giải thích một khối lệnh, phương thức quá dài, hoặc trong đó vừa có nghiệp vụ vừa có thao tác chi tiết như cắt chuỗi. Khi đó biến chú thích thành tên phương thức.

</details>

<details>
<summary><b>Câu 15:</b> Các bước để trừu tượng hóa một đoạn code cụ thể là gì?</summary>

Tách phần giữ nguyên và phần thay đổi, đặt tên cho phần thay đổi theo mục đích, rồi cho phần giữ nguyên chỉ phụ thuộc vào cái tên đó, thường là một interface.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao nên đặt tên interface là <code>CustomerNotifier</code> thay vì <code>SmsSender</code>?</summary>

Vì tên theo mục đích vẫn đúng khi đổi cách làm: SMS, Zalo hay cuộc gọi đều là báo cho khách. Tên theo công nghệ sẽ sai ngay khi có kênh khác.

</details>

<details>
<summary><b>Câu 17:</b> Dependency Inversion Principle là gì?</summary>

Chữ D trong SOLID: mức cao không phụ thuộc vào mức thấp, cả hai phụ thuộc vào trừu tượng. Ví dụ service đặt lịch và lớp gửi SMS cùng phụ thuộc vào interface `CustomerNotifier`.

</details>

<details>
<summary><b>Câu 18:</b> Dependency Inversion khác Dependency Injection thế nào?</summary>

Dependency Inversion là nguyên tắc thiết kế: phụ thuộc vào trừu tượng. Dependency Injection là kỹ thuật: đưa đối tượng cần dùng từ bên ngoài vào, thường qua constructor. DI là cách phổ biến để thực hiện nguyên tắc đó.

</details>

### Rò rỉ

<details>
<summary><b>Câu 19:</b> Leaky abstraction là gì?</summary>

Là khi người dùng vẫn phải biết chi tiết bên trong thì mới dùng đúng, dù chi tiết đó đáng lẽ được giấu.

</details>

<details>
<summary><b>Câu 20:</b> Kể các kiểu rò rỉ thường gặp.</summary>

Qua kiểu dữ liệu như trả về `ResultSet`, qua exception như ném `SQLException`, qua thứ tự gọi bắt buộc như `open` rồi `close`, qua tham số kỹ thuật như `useCache`, và qua hiệu năng như `LinkedList.get(i)`.

</details>

<details>
<summary><b>Câu 21:</b> Repository ném <code>SQLException</code> lên service có vấn đề gì? Sửa thế nào?</summary>

Service phải biết bên dưới dùng SQL, nên không đổi cách lưu được. Repository nên bắt lại và ném exception của tầng mình, truyền lỗi gốc làm `cause` để còn tra được.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao phải giữ <code>cause</code> khi dịch exception?</summary>

Để khi có sự cố còn thấy được nguyên nhân thật trong stack trace. Bỏ mất nó thì chỉ biết là hỏng, không biết vì sao.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao duyệt <code>LinkedList</code> bằng <code>get(i)</code> rất chậm?</summary>

Mỗi lần `get(i)` phải đi từng nút từ đầu hoặc cuối tới vị trí `i`. Duyệt n phần tử tốn khoảng n bình phương bước. Dùng `for-each` thì chỉ đi một lượt.

</details>

<details>
<summary><b>Câu 24:</b> Dùng JPA rồi có cần biết SQL không?</summary>

Có. JPA giấu SQL khi viết code hằng ngày, nhưng khi truy vấn chậm hoặc sinh ra quá nhiều câu lệnh thì phải hiểu SQL và index mới tìm ra nguyên nhân. Trừu tượng nào cũng có lúc rò rỉ.

</details>

### Mức độ hợp lý

<details>
<summary><b>Câu 25:</b> Thừa trừu tượng gây hại gì?</summary>

Phải đi qua nhiều lớp mới tới chỗ làm việc thật, khó đọc, khó tìm lỗi, thêm tính năng nhỏ cũng phải sửa nhiều file.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao nói trừu tượng sai tệ hơn trùng lặp?</summary>

Code trùng lặp thì dễ thấy và dễ gộp sau. Trừu tượng sai thì nhiều nơi đã phụ thuộc vào nó, mỗi yêu cầu mới lại thêm tham số và nhánh `if`, càng để lâu càng khó gỡ.

</details>

<details>
<summary><b>Câu 27:</b> Khi nào nên tạo interface ngay từ đầu?</summary>

Ở ranh giới với hệ thống bên ngoài như database, cổng thanh toán, dịch vụ email, vì cần bản giả để test và những phần này hay thay đổi.

</details>

<details>
<summary><b>Câu 28:</b> Một phương thức có nhiều tham số <code>boolean</code> cho thấy điều gì?</summary>

Thường là nhiều hành vi khác nhau bị gộp vào một chỗ. Nên tách thành các phương thức có tên riêng.

</details>

<details>
<summary><b>Câu 29:</b> Làm sao biết hai đoạn code giống nhau có nên gộp không?</summary>

Hỏi: nếu một bên thay đổi thì bên kia có phải đổi theo không? Có thì chúng cùng một ý nghĩa, nên gộp. Không thì chỉ tình cờ giống nhau, để riêng.

</details>

<details>
<summary><b>Câu 30:</b> Bạn được giao một phương thức 300 dòng khó đọc. Bắt đầu từ đâu?</summary>

Viết test hoặc ít nhất ghi lại kết quả hiện tại để so sánh, rồi tìm các khối lệnh làm một việc, tách từng khối thành phương thức có tên rõ ràng, chạy kiểm tra sau mỗi lần tách. Chưa cần tạo interface nào ở bước này.

</details>

---

| [« Bài 8: Giao diện](./08-interface.md) | [Về đầu trang](#bài-9-tính-trừu-tượng-abstraction) | [Phần Collections: Tổng quan »](../collections/01-overview.md) |
| :--- | :---: | ---: |
