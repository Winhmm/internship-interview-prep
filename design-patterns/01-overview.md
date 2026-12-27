# Bài mở đầu: Design Pattern là gì?

> **Design Patterns · Bài mở đầu**
>
> Bạn viết code chạy được, nhưng cứ mỗi lần thêm tính năng là phải sửa năm chỗ. Hàng triệu người đã gặp đúng những bài toán đó trước bạn, và họ đã tìm ra vài lời giải tốt, đặt tên cho chúng. Những lời giải có tên ấy gọi là **design pattern**. Bài này chưa dạy kỹ pattern nào. Nó cho bạn thấy một pattern **sinh ra từ đâu**, cách đọc sơ đồ, và cách chọn đúng pattern, để mười bài sau đi rất nhẹ.

**Sau bài này bạn sẽ nắm được:**

- [x] Nói được design pattern là gì bằng một câu đơn giản
- [x] Tự tay biến một đoạn `if/else` rối thành một pattern, từng bước một
- [x] Kể được ba nhóm pattern và mỗi nhóm lo việc gì
- [x] Đọc được sơ đồ lớp: mũi tên nào nghĩa là gì, ứng với dòng code nào
- [x] Biết khi nào **không** nên dùng pattern

**Bản đồ bài học:**

```mermaid
mindmap
  root((Design Pattern))
    Là gì
      Lời giải có tên
      Không phải thư viện
    Ba nhóm
      Khởi tạo
      Cấu trúc
      Hành vi
    Nền tảng
      Viết theo interface
      Chứa thay vì kế thừa
      Tách phần hay đổi
    Dùng đúng
      Có vấn đề mới dùng
      Đừng nhồi nhét
```

> [!TIP]
> **Cách học (và cách dạy) phần này hiệu quả:**
> 1. Đừng học thuộc sơ đồ. Với mỗi pattern, nhớ **một câu chuyện** và **một nỗi đau** mà nó chữa. Có hai thứ đó thì tự vẽ lại được sơ đồ.
> 2. Khi dạy, luôn cho xem code **chưa có** pattern trước, rồi đưa ra một yêu cầu mới. Để người học tự sửa và tự thấy mệt, lúc đó mới giới thiệu pattern.
> 3. Mỗi pattern, hãy gõ lại ví dụ rồi **đổi đề**: quán phở thành tiệm hoa, gửi SMS thành gửi email. Đổi được đề là đã hiểu.

> [!NOTE]
> **Kiến thức cần có trước:** [Interface](../java-core/oop/08-interface.md), [Đa hình](../java-core/oop/06-polymorphism.md), [Abstract class](../java-core/oop/07-abstract-class.md). Nên đọc thêm [SOLID](../java-core/oop/15-solid.md), vì pattern chính là SOLID đem ra dùng.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ có phần kết quả đều đã được biên dịch và chạy thật bằng JDK 21, ví dụ có Spring thì chạy với Spring Framework 7 (muốn tự chạy thì dán vào một project Spring Boot).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Design pattern là gì?](#1-design-pattern-là-gì)
2. [Xem một pattern ra đời](#2-xem-một-pattern-ra-đời)
3. [Ba nhóm pattern](#3-ba-nhóm-pattern)
4. [Đọc sơ đồ lớp](#4-đọc-sơ-đồ-lớp)
5. [Ba ý nằm dưới mọi pattern](#5-ba-ý-nằm-dưới-mọi-pattern)
6. [Dùng bao nhiêu là vừa?](#6-dùng-bao-nhiêu-là-vừa)
7. [Gặp chuyện này thì nghĩ tới pattern nào?](#7-gặp-chuyện-này-thì-nghĩ-tới-pattern-nào)
8. [Pattern có sẵn quanh bạn](#8-pattern-có-sẵn-quanh-bạn)
9. [Cách học một pattern](#9-cách-học-một-pattern)
10. [Đoán pattern](#10-đoán-pattern)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Một thành phố có những ngã tư hay kẹt xe. Kỹ sư giao thông không ngồi nghĩ lại từ đầu cho từng ngã tư. Họ có sẵn vài lời giải đã được thử ở hàng nghìn nơi:

- Xe vừa phải: đặt **đèn tín hiệu**.
- Xe từ nhiều hướng, không quá đông: làm **vòng xoay**.
- Hai dòng xe đều rất đông: xây **cầu vượt**.

Để ý bốn điều:

1. Mỗi lời giải có **tên**. Nói "chỗ này làm vòng xoay" là cả phòng họp hiểu ngay, không cần vẽ.
2. Vòng xoay **không phải là một khối bê tông đúc sẵn** để bê từ nơi khác về. Mỗi ngã tư phải tự xây một cái, to nhỏ khác nhau, nhưng cùng một ý.
3. Mỗi lời giải hợp với **một loại vấn đề**, và có **cái giá** của nó. Cầu vượt rất tốn tiền.
4. Đường làng vắng tanh mà xây cầu vượt là **làm hỏng**, không phải làm tốt.

![Ba ngã tư khác nhau dùng ba lời giải có tên: đèn tín hiệu, vòng xoay, cầu vượt, và một đường làng không cần gì cả](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/overview-story.png)

Thay "ngã tư" bằng "đoạn code hay phải sửa", bạn có ngay định nghĩa của design pattern.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Design pattern (mẫu thiết kế)** | Lời giải đã được thử nhiều lần cho một vấn đề hay gặp khi thiết kế code | Vòng xoay, cầu vượt |
| **Client** | Đoạn code **dùng** các lớp trong pattern. Không phải máy khách | Người lái xe đi qua ngã tư |
| **Interface** | Bản mô tả "làm được gì", không nói làm thế nào | Ổ cắm điện |
| **Lớp cụ thể (concrete class)** | Lớp viết đủ phần thân, `new` ra được | Cái quạt cắm vào ổ |
| **Composition (chứa)** | Một đối tượng giữ một đối tượng khác bên trong để nhờ việc | Xe chứa động cơ |
| **Kế thừa (inheritance)** | Lớp con nhận mọi thứ của lớp cha | Con giống cha |
| **Refactoring** | Sửa cách viết code mà kết quả giữ nguyên | Sắp lại tủ đồ |
| **Over-engineering** | Làm phức tạp hơn mức cần thiết | Xây cầu vượt ở đường làng |

### Lộ trình của phần này

Có 23 pattern kinh điển, nhưng đi làm hằng ngày bạn gặp đi gặp lại khoảng mười cái. Phần này dạy kỹ mười cái đó:

![Lộ trình mười pattern chia ba nhóm: khởi tạo, cấu trúc, hành vi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/overview-roadmap.png)

| Thứ tự | Bài | Trả lời câu hỏi | Mức độ |
| :---: | :--- | :--- | :--- |
| 1 | **Design Pattern là gì?** (đang ở đây) | Pattern từ đâu ra, đọc sơ đồ thế nào? | Dễ |
| 2 | [Singleton](./creational/01-singleton.md) | Làm sao cả chương trình chỉ có **một** đối tượng? | Dễ, nhiều bẫy |
| 3 | [Factory Method](./creational/02-factory-method.md) | Ai quyết định `new` lớp nào? | Vừa |
| 4 | [Builder](./creational/03-builder.md) | Tạo một đối tượng có mười tùy chọn thế nào cho dễ đọc? | Dễ |
| 5 | [Adapter](./structural/01-adapter.md) | Hai bên không khớp kiểu thì nối thế nào? | Dễ |
| 6 | [Decorator](./structural/02-decorator.md) | Thêm tính năng mà không sửa lớp cũ? | Vừa |
| 7 | [Facade](./structural/03-facade.md) | Giấu một đống việc rắc rối sau một nút bấm? | Dễ |
| 8 | [Proxy](./structural/04-proxy.md) | Đứng chặn trước một đối tượng để kiểm soát? | Vừa |
| 9 | [Strategy](./behavioral/01-strategy.md) | Đổi cách làm mà không đụng tới chỗ dùng? | Dễ |
| 10 | [Observer](./behavioral/02-observer.md) | Một nơi thay đổi, nhiều nơi tự biết? | Vừa |
| 11 | [Template Method](./behavioral/03-template-method.md) | Quy trình giống nhau, chỉ khác vài bước? | Dễ |

- **Mới học lần đầu:** đi theo thứ tự trên, hoặc nhảy tới Strategy trước vì nó dễ thấy ích lợi nhất.
- **Sắp phỏng vấn thực tập:** ưu tiên Singleton, Factory Method, Builder, Strategy, Observer.
- **Đang học Spring Boot:** ưu tiên Proxy, Strategy, Template Method, vì Spring xây trên ba cái này.

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Hiểu pattern là gì, đọc được sơ đồ trong các bài sau |
| **Lần hai** | 5, 6, 7 | Biết chọn pattern, biết khi nào dừng |
| **Khi ôn phỏng vấn** | 8, 9, 10 | Kể được pattern có sẵn trong Java và Spring |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Design pattern là gì?

### 1.1. Định nghĩa

> **Design pattern** là lời giải đã được đúc kết cho một vấn đề **hay gặp** khi thiết kế code. Nó là một **ý tưởng sắp xếp** các lớp và đối tượng, có tên gọi chung để mọi người nói chuyện với nhau.

Mỗi pattern luôn có đủ bốn phần. Trong mọi bài sau, bạn sẽ gặp lại đúng bốn phần này:

| Phần | Trả lời | Ví dụ với vòng xoay |
| :--- | :--- | :--- |
| **Tên** | Gọi nó là gì? | Vòng xoay |
| **Vấn đề** | Khi nào thì cần? | Xe tới từ nhiều hướng, không quá đông |
| **Lời giải** | Sắp xếp các phần thế nào? | Mọi xe đi vòng cùng một chiều quanh đảo tròn |
| **Cái giá** | Được gì, mất gì? | Không phải chờ đèn, nhưng tốn đất |

### 1.2. Không phải là gì?

| Hay bị nhầm với | Khác ở chỗ |
| :--- | :--- |
| **Thư viện** | Thư viện là code tải về dùng ngay. Pattern là ý tưởng, bạn **tự viết** lại cho bài toán của mình |
| **Framework** (Spring Boot) | Framework là bộ khung có sẵn, và bên trong nó **dùng** rất nhiều pattern |
| **Thuật toán** (sắp xếp, tìm kiếm) | Thuật toán chỉ cách **tính ra** kết quả. Pattern chỉ cách **chia việc** giữa các lớp |
| **Nguyên tắc** (SOLID) | Nguyên tắc nói **nên** thế nào. Pattern là một cách làm cụ thể để đạt được điều đó |

### 1.3. Từ đâu ra?

Năm 1994, bốn tác giả Erich Gamma, Richard Helm, Ralph Johnson và John Vlissides xuất bản cuốn sách *Design Patterns*. Họ không phát minh ra gì mới. Họ **quan sát** các phần mềm tốt, thấy những cách sắp xếp cứ lặp đi lặp lại, rồi ghi lại 23 cái và đặt tên. Vì có bốn người nên sách hay được gọi là **GoF** (Gang of Four, "bộ tứ").

Nghe ai nói "GoF pattern" thì hiểu là một trong 23 pattern của cuốn sách đó.

### 1.4. Học để làm gì?

- **Nói chuyện nhanh hơn.** "Chỗ này dùng Strategy" thay cho năm phút giải thích.
- **Đọc code người khác dễ hơn.** Thấy tên lớp `OrderBuilder`, `UserFactory`, `LoggingDecorator` là đoán được nó làm gì.
- **Khỏi mò lại từ đầu.** Người đi trước đã vấp và đã ghi lại cái giá phải trả.
- **Đi phỏng vấn.** Gần như chắc chắn được hỏi ít nhất một câu.

---

## 2. Xem một pattern ra đời

Đọc định nghĩa thì mơ hồ. Cách dễ hiểu nhất là tự đi lại con đường: bắt đầu từ code bình thường, gặp vấn đề, sửa từng bước nhỏ. Tới cuối mục này bạn sẽ có một pattern thật, tự mình làm ra.

### 2.1. Bước 0: code đầu tiên

Cửa hàng giao hàng, phí tùy cách giao:

```java
public class Main {
    static int shippingFee(String type, int km) {
        if (type.equals("STANDARD")) {
            return 15_000;
        } else if (type.equals("EXPRESS")) {
            return 20_000 + km * 5_000;
        }
        throw new IllegalArgumentException("Unknown type: " + type);
    }

    public static void main(String[] args) {
        System.out.println(shippingFee("STANDARD", 4));
        System.out.println(shippingFee("EXPRESS", 4));
    }
}
```

**Kết quả:**

```text
15000
40000
```

Code này **ổn**. Ngắn, dễ đọc, chạy đúng. Nếu cửa hàng mãi chỉ có hai cách giao thì cứ để vậy.

### 2.2. Bước 1: yêu cầu mới, và nỗi đau

Tháng sau, sếp muốn thêm "giao bằng drone". Rồi trang quản lý cần hiện **tên** từng cách giao. Rồi cần biết **mấy giờ** thì tới. Mỗi yêu cầu lại sinh ra một chuỗi `if` y hệt:

```java
class Shipping {
    int fee(String type, int km) {
        if (type.equals("STANDARD")) {
            return 15_000;
        } else if (type.equals("EXPRESS")) {
            return 20_000 + km * 5_000;
        } else if (type.equals("DRONE")) {
            return 50_000;
        }
        throw new IllegalArgumentException(type);
    }

    int hours(String type, int km) {
        if (type.equals("STANDARD")) {
            return 48;
        } else if (type.equals("EXPRESS")) {
            return 2;
        }                                        // quên DRONE rồi!
        throw new IllegalArgumentException(type);
    }

    String label(String type) {
        return type.equals("EXPRESS") ? "Giao nhanh" : "Giao thường";    // DRONE hiện sai tên
    }
}
```

Đếm nỗi đau:

- Thêm **một** cách giao phải sửa **ba** chỗ.
- Quên một chỗ thì trình biên dịch **không báo**. Khách gặp lỗi mới biết.
- Mọi thứ về drone nằm rải rác. Muốn hiểu drone phải đọc cả lớp.

### 2.3. Bước 2: tìm phần hay thay đổi

Nhìn lại và hỏi: **cái gì thay đổi, cái gì đứng yên?**

- Đứng yên: cách giao nào cũng có phí, có số giờ, có tên.
- Thay đổi: con số cụ thể của từng cách.

Phần đứng yên thành một **interface**. Mỗi cách giao thành một **lớp**, gom đủ mọi thứ của riêng nó:

```java
interface ShippingMethod {                          // phần đứng yên
    int fee(int km);

    int hours(int km);

    String label();
}

class Standard implements ShippingMethod {          // mỗi cách giao một lớp
    public int fee(int km) {
        return 15_000;
    }

    public int hours(int km) {
        return 48;
    }

    public String label() {
        return "Standard";
    }
}

class Express implements ShippingMethod {
    public int fee(int km) {
        return 20_000 + km * 5_000;
    }

    public int hours(int km) {
        return 2;
    }

    public String label() {
        return "Express";
    }
}

class Drone implements ShippingMethod {             // THÊM MỚI: chỉ viết một lớp, không sửa dòng nào ở trên
    public int fee(int km) {
        return 50_000;
    }

    public int hours(int km) {
        return 1;
    }

    public String label() {
        return "Drone";
    }
}

class Order {
    private final int km;
    private final ShippingMethod shipping;          // chỉ biết interface

    Order(int km, ShippingMethod shipping) {
        this.km = km;
        this.shipping = shipping;
    }

    void print() {
        System.out.println(shipping.label() + ": " + shipping.fee(km) + " VND, " + shipping.hours(km) + "h");
    }
}

public class Main {
    public static void main(String[] args) {
        new Order(4, new Standard()).print();
        new Order(4, new Express()).print();
        new Order(4, new Drone()).print();
    }
}
```

**Kết quả:**

```text
Standard: 15000 VND, 48h
Express: 40000 VND, 2h
Drone: 50000 VND, 1h
```

### 2.4. Bước 3: so lại

| Khi cần | Trước | Sau |
| :--- | :--- | :--- |
| Thêm một cách giao | Sửa 3 phương thức | Viết 1 lớp mới |
| Quên một phần | Chạy mới biết | **Không biên dịch được**, vì chưa cài đủ interface |
| Tìm hiểu "drone" | Đọc cả lớp `Shipping` | Mở lớp `Drone` |
| `Order` có phải sửa không? | Có khi | Không |

Kiểm tra dòng thứ hai: thử viết một cách giao mới mà quên `label()`.

```java
interface ShippingMethod {
    int fee(int km);

    String label();
}

class Robot implements ShippingMethod {
    public int fee(int km) {
        return 30_000;
    }
}
```

**Lỗi biên dịch:**

```text
Main.java:7: error: Robot is not abstract and does not override abstract method label() in ShippingMethod
class Robot implements ShippingMethod {
^
```

Lỗi hiện ra ngay lúc gõ, thay vì lúc khách bấm đặt hàng.

### 2.5. Bạn vừa viết Strategy

Cách sắp xếp trên có tên: **Strategy**. Bạn không cần biết tên nó để viết ra được. Đó chính là ý nghĩa của câu "pattern được **tìm thấy**, không phải được phát minh".

Biết tên thì thêm được hai điều: nói cho đồng đội trong một từ, và tra được những người khác đã gặp rắc rối gì khi dùng nó. Bài [Strategy](./behavioral/01-strategy.md) đi tiếp từ đây.

> [!IMPORTANT]
> Hãy nhớ thứ tự: **vấn đề trước, pattern sau**. Người mới hay làm ngược: học xong Strategy rồi đi tìm chỗ để nhét vào.

---

## 3. Ba nhóm pattern

### 3.1. Mỗi nhóm lo một loại câu hỏi

![Ba nhóm pattern ví như làm nhà: khởi tạo là sản xuất gạch, cấu trúc là ghép gạch thành nhà, hành vi là người trong nhà phối hợp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/overview-groups.png)

| Nhóm | Câu hỏi | Ví như làm nhà |
| :--- | :--- | :--- |
| **Khởi tạo (Creational)** | **Tạo** đối tượng thế nào? | Lấy gạch, cửa, kính từ đâu |
| **Cấu trúc (Structural)** | **Ghép** các đối tượng thành thứ lớn hơn thế nào? | Lắp chúng thành căn nhà |
| **Hành vi (Behavioral)** | Các đối tượng **phối hợp và chia việc** thế nào? | Người trong nhà ai làm gì, báo cho ai |

### 3.2. Danh sách 23 pattern

Chưa cần nhớ hết. Những dòng in đậm là mười cái được dạy kỹ trong phần này:

| Nhóm | Pattern | Một câu |
| :--- | :--- | :--- |
| Khởi tạo | **Singleton** | Cả chương trình chỉ có một đối tượng |
| | **Factory Method** | Để lớp con quyết định tạo cái gì |
| | **Builder** | Tạo đối tượng phức tạp qua từng bước có tên |
| | Abstract Factory | Tạo cả một bộ đối tượng đi cùng nhau |
| | Prototype | Tạo mới bằng cách sao chép một cái có sẵn |
| Cấu trúc | **Adapter** | Cục chuyển đổi giữa hai kiểu không khớp |
| | **Decorator** | Bọc thêm một lớp để thêm tính năng |
| | **Facade** | Một nút bấm giấu cả đống việc phía sau |
| | **Proxy** | Người đại diện đứng chặn trước |
| | Composite | Một món và một nhóm món được dùng như nhau (thư mục và file) |
| | Bridge | Tách hai chiều thay đổi thành hai cây lớp |
| | Flyweight | Dùng chung phần giống nhau để đỡ tốn bộ nhớ |
| Hành vi | **Strategy** | Tháo lắp được cách làm |
| | **Observer** | Đăng ký nhận tin, có gì mới thì được báo |
| | **Template Method** | Lớp cha viết quy trình, lớp con điền vài bước |
| | State | Đổi trạng thái thì đổi luôn cách cư xử |
| | Command | Gói một yêu cầu thành đối tượng để xếp hàng, hoàn tác |
| | Chain of Responsibility | Chuyền yêu cầu qua một dãy người xử lý |
| | Iterator | Đi qua từng phần tử mà không cần biết bên trong |
| | Mediator | Mọi người nói qua một người trung gian |
| | Memento | Chụp lại trạng thái để quay về |
| | Visitor | Thêm việc mới cho một bộ lớp mà không sửa chúng |
| | Interpreter | Hiểu và chạy một ngôn ngữ nhỏ |

Bạn đã dùng vài cái mà không biết: vòng lặp `for (String s : list)` chạy bằng **Iterator**, `StringBuilder` lấy ý từ **Builder**, `list.sort(comparator)` chính là **Strategy**.

---

## 4. Đọc sơ đồ lớp

Bài nào về pattern cũng có một sơ đồ lớp. Chỉ cần biết **năm ký hiệu** là đọc được hết.

### 4.1. Một ô là một lớp

```mermaid
classDiagram
    class Order {
        -int km
        -ShippingMethod shipping
        +print() void
    }
    class ShippingMethod {
        <<interface>>
        +fee(int km) int
    }
```

- Phần trên là tên, phần giữa là thuộc tính, phần dưới là phương thức.
- Dấu `-` là `private`, dấu `+` là `public`, dấu `#` là `protected`.
- Chữ `«interface»` hay `«abstract»` cho biết loại.

### 4.2. Bốn loại mũi tên

```mermaid
classDiagram
    direction LR
    class ShippingMethod {
        <<interface>>
    }
    Animal <|-- Dog : 1. kế thừa
    ShippingMethod <|.. Drone : 2. cài đặt
    Order o--> ShippingMethod : 3. chứa
    Main ..> Order : 4. dùng
```

| Số | Hình dạng | Nghĩa | Dòng code tương ứng |
| :---: | :--- | :--- | :--- |
| 1 | Nét **liền**, đầu tam giác rỗng | Kế thừa | `class Dog extends Animal` |
| 2 | Nét **đứt**, đầu tam giác rỗng | Cài đặt interface | `class Drone implements ShippingMethod` |
| 3 | Nét liền, đuôi hình thoi | **Chứa**: giữ trong thuộc tính | `private final ShippingMethod shipping;` |
| 4 | Nét đứt, đầu mũi tên thường | **Dùng tạm**: tham số, biến cục bộ, hoặc `new` ra | `new Order(4, ...)` |

**Mẹo nhớ chiều:** mũi tên luôn chỉ về phía **thứ mà nó cần biết**. `Drone` cần biết `ShippingMethod` để cài đặt, nên mũi tên đi từ `Drone` tới `ShippingMethod`. Chiều ngược lại không có: `ShippingMethod` không hề biết `Drone` tồn tại.

### 4.3. Đọc thử

Sơ đồ của ví dụ ở mục 2:

```mermaid
classDiagram
    direction TB
    class ShippingMethod {
        <<interface>>
        +fee(int km) int
        +hours(int km) int
        +label() String
    }
    class Order {
        -ShippingMethod shipping
        +print()
    }
    Order o--> ShippingMethod
    ShippingMethod <|.. Standard
    ShippingMethod <|.. Express
    ShippingMethod <|.. Drone
```

Đọc thành lời: "`Order` chứa một `ShippingMethod`. Có ba lớp cài đặt `ShippingMethod`." Và nhìn kỹ một điều **không có** trên hình: không có mũi tên nào từ `Order` tới `Drone`. Đó là lý do thêm drone mà không phải sửa `Order`.

> **Khi xem sơ đồ của một pattern, hãy tìm những mũi tên bị thiếu.** Chỗ không có mũi tên là chỗ hai bên không dính vào nhau, và đó thường là toàn bộ lý do pattern tồn tại.

---

## 5. Ba ý nằm dưới mọi pattern

Mười pattern trong phần này trông khác nhau, nhưng đều dựng trên ba ý. Nắm ba ý này thì học pattern nào cũng nhanh.

### 5.1. Viết theo interface, đừng viết theo lớp cụ thể

```java
import java.util.ArrayList;

class Cart {
    private final ArrayList<String> items = new ArrayList<>();      // dính vào lớp cụ thể

    ArrayList<String> items() {                                     // và bắt mọi người khác dính theo
        return items;
    }
}
```

Mai muốn đổi sang `LinkedList` thì mọi nơi gọi `items()` đều hỏng. Khai báo kiểu `List` thì chỉ sửa đúng chỗ `new`. Quy tắc: **bên trái dấu bằng là interface, bên phải mới là lớp cụ thể.**

### 5.2. Ưu tiên chứa hơn kế thừa

Người giao hàng có hai điều thay đổi: **đi bằng gì** (xe máy, xe đạp, ô tô) và **chở gì** (đồ ăn, giấy tờ, hàng dễ vỡ). Dùng kế thừa thì phải viết một lớp cho **mỗi cặp**:

```text
MotorbikeFoodShipper   MotorbikeDocumentShipper   MotorbikeFragileShipper
BicycleFoodShipper     BicycleDocumentShipper     BicycleFragileShipper
CarFoodShipper         CarDocumentShipper         CarFragileShipper        = 9 lớp
```

Thêm một loại xe là thêm ba lớp. Còn nếu người giao hàng **chứa** một phương tiện và một loại thùng:

```java
interface Vehicle {
    String move();
}

interface Box {
    String protect();
}

record Shipper(String name, Vehicle vehicle, Box box) {             // chứa, không kế thừa
    void deliver() {
        System.out.println(name + " " + vehicle.move() + ", " + box.protect());
    }
}

public class Main {
    public static void main(String[] args) {
        Vehicle motorbike = () -> "rides a motorbike";
        Vehicle bicycle = () -> "rides a bicycle";
        Box hot = () -> "food stays hot";
        Box soft = () -> "glass is wrapped";

        new Shipper("An", motorbike, hot).deliver();
        new Shipper("Binh", bicycle, soft).deliver();
        new Shipper("An", bicycle, hot).deliver();                  // hôm nay An đổi xe, không cần lớp mới
    }
}
```

**Kết quả:**

```text
An rides a motorbike, food stays hot
Binh rides a bicycle, glass is wrapped
An rides a bicycle, food stays hot
```

Ba loại xe **cộng** ba loại thùng là 6 lớp nhỏ, ghép được đủ 9 kiểu. Kế thừa thì **nhân**, chứa thì **cộng**.

![Kế thừa sinh ra ba nhân ba bằng chín lớp, còn chứa thì chỉ cần ba cộng ba bằng sáu mảnh ghép](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/overview-composition.png)

Ngoài ra, kế thừa đã chọn là cố định suốt đời. Chứa thì **đổi được lúc đang chạy**.

### 5.3. Tách phần hay thay đổi ra khỏi phần đứng yên

Đây là câu hỏi quan trọng nhất khi thiết kế, và bạn đã dùng nó ở mục 2.3. Mỗi pattern thật ra là một cách tách **một thứ hay đổi**:

| Pattern | Thứ hay đổi được tách ra |
| :--- | :--- |
| Factory Method | Tạo ra **lớp nào** |
| Builder | **Các tùy chọn** khi tạo |
| Adapter | **Giao diện** của bên khác |
| Decorator | **Tính năng thêm vào** |
| Facade | **Các bước rắc rối** phía sau |
| Proxy | **Việc làm trước và sau** khi gọi đối tượng thật |
| Strategy | **Cách làm** |
| Observer | **Ai cần được báo** |
| Template Method | **Vài bước** trong một quy trình |

---

## 6. Dùng bao nhiêu là vừa?

### 6.1. Cái giá của pattern

Bài mở đầu này cũng phải nói thật: pattern **không miễn phí**.

- Thêm lớp, thêm file. Một việc trước đọc 10 dòng, giờ phải mở 4 file.
- Người mới vào nhóm mất thời gian hiểu vì sao lại vòng vèo.
- Dùng sai thì **khó sửa hơn** là không dùng.

Đây là chương trình in lời chào, viết bởi người vừa học xong 23 pattern:

```java
interface Greeting {
    String text();
}

class HelloGreeting implements Greeting {
    public String text() {
        return "Hello";
    }
}

class GreetingFactory {
    private static final GreetingFactory INSTANCE = new GreetingFactory();

    static GreetingFactory getInstance() {
        return INSTANCE;
    }

    Greeting create() {
        return new HelloGreeting();
    }
}

interface GreetingStrategy {
    void greet(Greeting greeting);
}

public class Main {
    public static void main(String[] args) {
        GreetingStrategy strategy = g -> System.out.println(g.text());
        strategy.greet(GreetingFactory.getInstance().create());
    }
}
```

**Kết quả:**

```text
Hello
```

Ba pattern, bốn kiểu, để làm việc của `System.out.println("Hello")`. Đó là cầu vượt ở đường làng.

### 6.2. Khi nào thì nên dùng?

Ba dấu hiệu đáng để nghĩ tới pattern:

1. **Cùng một chuỗi `if/else` xuất hiện ở nơi thứ hai, thứ ba.**
2. **Thêm một tính năng nhỏ mà phải sửa nhiều file**, và lần nào cũng những file đó.
3. **Không viết được test** vì lớp này dính chặt với lớp kia.

Chưa có dấu hiệu nào thì **viết đơn giản nhất có thể**. Sửa thành pattern sau này không khó, bạn vừa làm ở mục 2 chỉ trong ba bước.

> **Quy tắc ba lần:** lần một viết thẳng. Lần hai thấy lặp thì ghi nhớ. Lần ba mới sửa thành pattern. Lúc đó bạn đã có ba ví dụ thật, nên biết chắc cái gì hay đổi, không phải đoán.

---

## 7. Gặp chuyện này thì nghĩ tới pattern nào?

Đọc cột bên trái, tìm câu giống nỗi khổ của bạn nhất:

| Nỗi khổ | Nghĩ tới |
| :--- | :--- |
| "Tạo hai cái là hỏng, phải dùng chung một cái" | Singleton (cân nhắc Dependency Injection trước) |
| "`new` khắp nơi, đổi lớp là sửa hai mươi chỗ" | Factory Method |
| "Constructor có tám tham số, gọi nhầm hoài" | Builder |
| "Thư viện bên kia viết kiểu khác, mà mình không sửa được" | Adapter |
| "Muốn thêm ghi log, thêm cache mà không đụng code cũ" | Decorator hoặc Proxy |
| "Muốn làm một việc phải gọi năm lớp đúng thứ tự" | Facade |
| "Phải kiểm tra quyền trước khi cho gọi" | Proxy |
| "`if/else` chọn cách tính, cứ dài ra mãi" | Strategy |
| "Chỗ này đổi thì ba chỗ kia phải biết" | Observer |
| "Mấy lớp gần y như nhau, chỉ khác một đoạn ở giữa" | Template Method |

```mermaid
flowchart TD
    A{"Khó ở chỗ nào?"} -- "Lúc tạo đối tượng" --> B{"Vấn đề là gì?"}
    A -- "Lúc ghép các lớp" --> C{"Vấn đề là gì?"}
    A -- "Lúc chia việc" --> D{"Vấn đề là gì?"}
    B -- "Phải có đúng một" --> B1["Singleton"]
    B -- "Chưa biết tạo lớp nào" --> B2["Factory Method"]
    B -- "Quá nhiều tùy chọn" --> B3["Builder"]
    C -- "Không khớp kiểu" --> C1["Adapter"]
    C -- "Muốn thêm tính năng" --> C2["Decorator"]
    C -- "Quá nhiều bước" --> C3["Facade"]
    C -- "Muốn kiểm soát" --> C4["Proxy"]
    D -- "Nhiều cách làm một việc" --> D1["Strategy"]
    D -- "Một nơi đổi, nhiều nơi cần biết" --> D2["Observer"]
    D -- "Quy trình giống, vài bước khác" --> D3["Template Method"]
```

---

## 8. Pattern có sẵn quanh bạn

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đây là cách chứng minh pattern không phải lý thuyết: bạn đã gọi chúng cả trăm lần.

| Pattern | Trong Java | Trong Spring Boot |
| :--- | :--- | :--- |
| Singleton | `Runtime.getRuntime()` | Mỗi bean mặc định chỉ có một đối tượng |
| Factory Method | `collection.iterator()` | `BeanFactory`, phương thức `@Bean` |
| Builder | `HttpRequest.newBuilder()` | `ResponseEntity.ok().header(...).body(...)` |
| Adapter | `new InputStreamReader(inputStream)` | `HandlerAdapter` bên trong Spring MVC |
| Decorator | `new BufferedReader(reader)` | Bọc thêm quanh request, response trong filter |
| Facade | `Files.readString(path)` | `JdbcClient`, `RestClient` |
| Proxy | `java.lang.reflect.Proxy` | `@Transactional`, `@Cacheable`, `@Async` |
| Strategy | `list.sort(comparator)` | `PasswordEncoder` |
| Observer | `PropertyChangeListener` | `@EventListener` |
| Template Method | `AbstractList` | `OncePerRequestFilter` |

Kiểm tra thử hai dòng:

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        System.out.println(Runtime.getRuntime() == Runtime.getRuntime());      // Singleton: luôn là một

        List<String> names = new ArrayList<>(List.of("Binh", "An", "Khanh"));
        names.sort(Comparator.naturalOrder());                                 // Strategy: cách so sánh thứ nhất
        System.out.println(names);
        names.sort(Comparator.comparing(String::length).reversed());           // Strategy: đổi cách, sort không đổi
        System.out.println(names);
    }
}
```

**Kết quả:**

```text
true
[An, Binh, Khanh]
[Khanh, Binh, An]
```

---

## 9. Cách học một pattern

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Các bài sau đều theo cùng một khung, trả lời **sáu câu hỏi**. Tự trả lời được cả sáu là đã nắm chắc pattern đó:

1. **Đau ở đâu?** Không có nó thì code khổ thế nào?
2. **Ví như chuyện gì** ngoài đời?
3. **Gồm những vai nào**, ai biết ai?
4. **Khi chạy**, lời gọi đi từ đâu tới đâu?
5. **Giá phải trả** là gì, khi nào **không** dùng?
6. **Dễ nhầm** với pattern nào, khác ở chỗ nào?

Câu 6 rất hay bị hỏi khi phỏng vấn, vì nhiều pattern có sơ đồ gần như **giống hệt nhau**. Ví dụ Decorator và Proxy đều là một lớp bọc quanh một lớp khác. Chúng khác nhau ở **mục đích**, không phải ở hình vẽ.

---

## 10. Đoán pattern

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đọc tình huống, đoán tên pattern trước khi mở đáp án. Chưa học kỹ cũng đoán được, nhờ bảng ở mục 7.

### 10.1. Ổ cắm khách sạn

Bạn mang laptop mua ở Anh về Việt Nam. Phích cắm ba chân vuông không vào được ổ hai lỗ tròn. Khách sạn cho mượn một cục chuyển.

<details>
<summary><b>Xem đáp án</b></summary>

**Adapter.** Hai bên đều đúng, chỉ là không khớp kiểu. Không sửa laptop, không sửa ổ điện, chỉ đặt một thứ ở giữa để chuyển đổi.

</details>

### 10.2. Kênh YouTube

Bạn bấm chuông ở một kênh. Mỗi khi kênh ra video, bạn nhận được thông báo. Chán thì bấm hủy.

<details>
<summary><b>Xem đáp án</b></summary>

**Observer.** Một nơi thay đổi (kênh), nhiều nơi tự được báo (người đăng ký). Người đăng ký vào ra lúc nào cũng được, kênh không cần sửa gì.

</details>

### 10.3. Đoạn code này

```java
DownloadJob job = DownloadJob.from("https://example.com")
        .timeout(5)
        .header("Accept", "text/html")
        .retry(3)
        .build();
```

<details>
<summary><b>Xem đáp án</b></summary>

**Builder.** Mỗi tùy chọn là một phương thức có tên, nối nhau, kết thúc bằng `build()`.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Học pattern xong đi tìm chỗ để nhét vào | Code rối hơn. Phải có vấn đề trước |
| 2 | Học thuộc sơ đồ mà không nhớ nó chữa nỗi đau gì | Hỏi "khi nào dùng" là bí |
| 3 | Nghĩ pattern là đoạn code mẫu để chép | Mỗi bài toán phải chỉnh lại cho vừa |
| 4 | Phân biệt pattern bằng sơ đồ | Nhiều cái giống hình. Phân biệt bằng **mục đích** |
| 5 | Dùng pattern cho thứ chưa bao giờ thay đổi | Thêm file mà không được gì |
| 6 | Đặt tên lớp là `Strategy`, `Observer` | Tên nên nói việc: `ShippingMethod`, `OrderListener` |
| 7 | Nghĩ dùng càng nhiều pattern càng giỏi | Giỏi là viết được code **đơn giản nhất** mà vẫn dễ đổi |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Design pattern** là lời giải có tên cho một vấn đề hay gặp khi thiết kế code. Là ý tưởng, không phải thư viện.
> - **Ba nhóm:** khởi tạo (tạo thế nào), cấu trúc (ghép thế nào), hành vi (phối hợp thế nào).
> - **Bốn phần:** tên, vấn đề, lời giải, cái giá.
> - **Sơ đồ:** tam giác rỗng là kế thừa hoặc cài đặt, hình thoi là chứa, nét đứt là dùng tạm. Hãy nhìn cả những mũi tên **không có**.
> - **Ba ý nền:** viết theo interface, chứa thay vì kế thừa, tách phần hay thay đổi.
> - **Vấn đề trước, pattern sau.** Chưa đau thì viết đơn giản nhất.

**Trả lời phỏng vấn trong 30 giây:** *"Design pattern là lời giải đã được đúc kết cho các vấn đề hay gặp khi thiết kế phần mềm hướng đối tượng. Có 23 pattern kinh điển, chia ba nhóm: khởi tạo, cấu trúc và hành vi. Lợi ích lớn nhất với em là có tên chung để trao đổi trong nhóm và code dễ mở rộng hơn. Em chỉ dùng khi thật sự có vấn đề, ví dụ khi một chuỗi if else lặp lại ở nhiều nơi thì em tách thành Strategy, vì dùng thừa cũng làm code khó đọc."*

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Đọc sơ đồ

Nhìn sơ đồ sau và viết ra khung code Java (chỉ cần khai báo lớp và thuộc tính):

```mermaid
classDiagram
    direction LR
    class Player {
        <<interface>>
        +play()
    }
    Player <|.. Mp3Player
    Car o--> Player
```

<details>
<summary><b>Gợi ý</b></summary>

Nét đứt với tam giác rỗng là `implements`. Hình thoi là một thuộc tính.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
interface Player {
    void play();
}

class Mp3Player implements Player {
    public void play() {
        System.out.println("playing mp3");
    }
}

class Car {
    private final Player player;                 // hình thoi: chứa

    Car(Player player) {
        this.player = player;
    }

    void turnOnMusic() {
        player.play();
    }
}

public class Main {
    public static void main(String[] args) {
        new Car(new Mp3Player()).turnOnMusic();
    }
}
```

**Kết quả:**

```text
playing mp3
```

`Car` không có mũi tên tới `Mp3Player`, nên trong lớp `Car` không được xuất hiện chữ `Mp3Player`.

</details>

### 13.2. Vừa: Tách phần hay đổi

Đoạn code dưới tính tiền gửi xe. Bãi xe sắp nhận thêm xe tải. Hãy sửa theo ba bước của mục 2 để thêm xe tải (20.000 mỗi giờ) mà không phải sửa code cũ nữa.

```java
class Parking {
    int price(String vehicle, int hours) {
        if (vehicle.equals("BIKE")) {
            return 5_000;
        } else if (vehicle.equals("CAR")) {
            return 10_000 * hours;
        }
        throw new IllegalArgumentException(vehicle);
    }
}
```

<details>
<summary><b>Gợi ý</b></summary>

Cái gì đứng yên? Xe nào cũng có một cách tính tiền theo số giờ. Interface chỉ cần đúng một phương thức, nên dùng được lambda.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.LinkedHashMap;
import java.util.Map;

interface ParkingRate {
    int price(int hours);
}

public class Main {
    public static void main(String[] args) {
        Map<String, ParkingRate> rates = new LinkedHashMap<>();
        rates.put("BIKE", hours -> 5_000);
        rates.put("CAR", hours -> 10_000 * hours);
        rates.put("TRUCK", hours -> 20_000 * hours);          // thêm mới: một dòng

        rates.forEach((name, rate) -> System.out.println(name + " 3h: " + rate.price(3)));
    }
}
```

**Kết quả:**

```text
BIKE 3h: 5000
CAR 3h: 30000
TRUCK 3h: 60000
```

Cách tính chỉ có một dòng thì lambda là đủ, không cần viết ba lớp. Khi nào mỗi loại xe có thêm tên, thêm giờ cấm, thì mới đổi thành lớp.

</details>

### 13.3. Khó: Bắt bệnh

Với mỗi tình huống, nói tên pattern nên nghĩ tới, **hoặc** nói "không cần pattern" kèm lý do:

1. Lớp `Report` có constructor 9 tham số, 6 cái thường để `null`.
2. Hàm tính thuế có `if` hai nhánh: có đăng ký kinh doanh và không có. Năm năm nay chưa đổi.
3. Khi đơn hàng được đặt, phải gửi mail, trừ kho, cộng điểm. Tháng nào cũng có thêm một việc nữa.
4. Để đặt vé phải gọi 5 lớp theo đúng thứ tự, đoạn đó bị chép ở 3 nơi.
5. Mọi phương thức của `BankService` cần ghi lại ai gọi, lúc nào, mà không được sửa `BankService`.

<details>
<summary><b>Gợi ý</b></summary>

Với mỗi câu, hỏi "cái gì hay thay đổi?". Không có gì thay đổi thì không cần pattern.

</details>

<details>
<summary><b>Lời giải</b></summary>

1. **Builder.** Các tùy chọn có tên, bỏ qua cái không cần.
2. **Không cần.** Hai nhánh, ổn định năm năm. Thêm interface chỉ làm khó đọc.
3. **Observer.** Danh sách "ai cần được báo" thay đổi liên tục, còn việc đặt hàng thì không.
4. **Facade.** Gom 5 bước vào một phương thức.
5. **Proxy** (hoặc Decorator). Bọc bên ngoài, làm thêm việc trước và sau mỗi lời gọi. Có nhiều phương thức thì dùng proxy động của Java hoặc AOP của Spring.

</details>

---

## 14. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Design pattern là gì?</summary>

Là lời giải đã được đúc kết và đặt tên cho một vấn đề hay gặp khi thiết kế code. Nó là cách sắp xếp các lớp và đối tượng, không phải đoạn code để chép.

</details>

<details>
<summary><b>Câu 2:</b> Design pattern khác thư viện ở chỗ nào?</summary>

Thư viện là code có sẵn, tải về rồi gọi. Pattern là ý tưởng, phải tự viết lại cho vừa với bài toán của mình.

</details>

<details>
<summary><b>Câu 3:</b> Design pattern khác thuật toán ở chỗ nào?</summary>

Thuật toán chỉ các bước để tính ra kết quả. Pattern chỉ cách chia trách nhiệm giữa các lớp.

</details>

<details>
<summary><b>Câu 4:</b> Một pattern gồm những phần nào?</summary>

Tên, vấn đề nó giải quyết, lời giải, và cái giá phải trả khi dùng.

</details>

<details>
<summary><b>Câu 5:</b> GoF là gì?</summary>

Là cách gọi tắt bốn tác giả của cuốn Design Patterns năm 1994, nơi ghi lại 23 pattern kinh điển.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao nói pattern được tìm thấy chứ không phải phát minh?</summary>

Các tác giả quan sát những cách sắp xếp lặp lại trong phần mềm tốt rồi đặt tên. Nhiều người tự viết ra pattern trước khi biết tên nó.

</details>

<details>
<summary><b>Câu 7:</b> Biết tên pattern thì lợi gì?</summary>

Trao đổi nhanh trong nhóm, đọc hiểu code người khác, và tra cứu được những rắc rối người đi trước đã gặp.

</details>

### Ba nhóm

<details>
<summary><b>Câu 8:</b> Kể ba nhóm design pattern và việc của mỗi nhóm.</summary>

Khởi tạo lo việc tạo đối tượng, cấu trúc lo việc ghép các đối tượng, hành vi lo việc chia việc và phối hợp giữa chúng.

</details>

<details>
<summary><b>Câu 9:</b> Singleton, Factory Method, Builder thuộc nhóm nào?</summary>

Nhóm khởi tạo, vì cả ba đều trả lời câu hỏi tạo đối tượng thế nào.

</details>

<details>
<summary><b>Câu 10:</b> Kể bốn pattern nhóm cấu trúc hay gặp.</summary>

Adapter, Decorator, Facade và Proxy.

</details>

<details>
<summary><b>Câu 11:</b> Strategy, Observer, Template Method thuộc nhóm nào?</summary>

Nhóm hành vi, vì chúng nói về cách các đối tượng phối hợp và chia việc.

</details>

<details>
<summary><b>Câu 12:</b> Vòng lặp for-each trên một danh sách dùng pattern nào?</summary>

Iterator. Nó đi qua từng phần tử mà không cần biết bên trong là mảng hay danh sách liên kết.

</details>

### Sơ đồ lớp

<details>
<summary><b>Câu 13:</b> Nét liền với tam giác rỗng nghĩa là gì?</summary>

Kế thừa, ứng với `extends`.

</details>

<details>
<summary><b>Câu 14:</b> Nét đứt với tam giác rỗng nghĩa là gì?</summary>

Cài đặt một interface, ứng với `implements`.

</details>

<details>
<summary><b>Câu 15:</b> Hình thoi ở đuôi mũi tên nghĩa là gì?</summary>

Chứa: lớp đó giữ đối tượng kia trong một thuộc tính.

</details>

<details>
<summary><b>Câu 16:</b> Mũi tên trong sơ đồ chỉ theo chiều nào?</summary>

Chỉ về phía thứ mà lớp đó cần biết. Lớp cài đặt chỉ về interface, còn interface không biết ai cài đặt mình.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao nên để ý những mũi tên không có trên sơ đồ?</summary>

Không có mũi tên nghĩa là hai bên không dính nhau, nên sửa bên này không ảnh hưởng bên kia. Đó thường là lý do pattern tồn tại.

</details>

### Ý nền

<details>
<summary><b>Câu 18:</b> "Viết theo interface" nghĩa là gì?</summary>

Khai báo biến, tham số, kiểu trả về bằng interface, chỉ nhắc tới lớp cụ thể ở chỗ tạo ra nó. Nhờ vậy đổi lớp cụ thể mà nơi dùng không phải sửa.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao nên ưu tiên chứa hơn kế thừa?</summary>

Kế thừa làm số lớp nhân lên khi có nhiều chiều thay đổi, và không đổi được lúc chạy. Chứa thì ghép tự do và thay được bất cứ lúc nào.

</details>

<details>
<summary><b>Câu 20:</b> Có 3 loại xe và 3 loại thùng, dùng kế thừa cần mấy lớp, dùng cách chứa cần mấy lớp?</summary>

Kế thừa cần 9 lớp, mỗi cặp một lớp. Chứa chỉ cần 6 lớp nhỏ rồi ghép với nhau.

</details>

<details>
<summary><b>Câu 21:</b> Câu hỏi quan trọng nhất khi thiết kế là gì?</summary>

Cái gì hay thay đổi và cái gì đứng yên. Tách phần hay thay đổi ra thì sửa nó không ảnh hưởng phần còn lại.

</details>

<details>
<summary><b>Câu 22:</b> Pattern liên quan gì tới SOLID?</summary>

SOLID là nguyên tắc, nói nên thiết kế thế nào. Pattern là những cách làm cụ thể để đạt các nguyên tắc đó, ví dụ Strategy giúp thêm mới mà không sửa code cũ.

</details>

### Dùng đúng

<details>
<summary><b>Câu 23:</b> Khi nào nên nghĩ tới việc dùng pattern?</summary>

Khi cùng một chuỗi if else lặp lại ở nhiều nơi, khi thêm tính năng nhỏ phải sửa nhiều file, hoặc khi không viết được test vì các lớp dính chặt.

</details>

<details>
<summary><b>Câu 24:</b> Khi nào không nên dùng?</summary>

Khi phần đó chưa từng thay đổi, hoặc code đơn giản đã đủ rõ. Thêm pattern lúc đó chỉ thêm file mà không được gì.

</details>

<details>
<summary><b>Câu 25:</b> Quy tắc ba lần nói gì?</summary>

Lần một viết thẳng, lần hai ghi nhớ là đang lặp, lần ba mới sửa thành pattern. Khi đó đã biết chắc cái gì hay thay đổi.

</details>

<details>
<summary><b>Câu 26:</b> Nhược điểm chung của pattern là gì?</summary>

Nhiều lớp và file hơn, phải nhảy qua lại mới hiểu một việc, người mới khó theo.

</details>

<details>
<summary><b>Câu 27:</b> Hai pattern có sơ đồ giống hệt nhau thì phân biệt bằng gì?</summary>

Bằng mục đích. Ví dụ Decorator bọc để thêm tính năng, còn Proxy bọc để kiểm soát việc truy cập.

</details>

### Trong thực tế

<details>
<summary><b>Câu 28:</b> Kể ba pattern có sẵn trong thư viện Java.</summary>

Strategy trong `list.sort(comparator)`, Decorator trong `new BufferedReader(reader)`, Factory Method trong `collection.iterator()`.

</details>

<details>
<summary><b>Câu 29:</b> <code>@Transactional</code> của Spring dùng pattern nào?</summary>

Proxy. Spring tạo một đối tượng đứng trước bean thật để mở và đóng transaction quanh mỗi lời gọi.

</details>

<details>
<summary><b>Câu 30:</b> Trả lời phỏng vấn "bạn đã dùng pattern nào" thế nào cho tốt?</summary>

Kể một vấn đề thật đã gặp, vì sao code cũ khó sửa, đã chọn pattern nào, và nó giúp được gì. Có ví dụ thật thuyết phục hơn đọc định nghĩa.

</details>

---

| [« Phần Java Core: SOLID](../java-core/oop/15-solid.md) | [Về đầu trang](#bài-mở-đầu-design-pattern-là-gì) | [Nhóm khởi tạo: Singleton »](./creational/01-singleton.md) |
| :--- | :---: | ---: |
