# Bài 2: Observer, có gì mới thì báo cho tôi

> **Design Patterns · Nhóm hành vi (Behavioral) · Bài 2/3**
>
> Đơn hàng vừa được đặt. Kho cần biết để trừ hàng, mail cần biết để gửi thư, bộ phận tích điểm cần biết để cộng điểm. Nếu lớp đặt hàng tự gọi từng nơi thì tháng nào nó cũng phải sửa. **Observer** đảo ngược lại: ai quan tâm thì **tự đăng ký**, có chuyện thì được báo. Nút bấm trên màn hình, thông báo YouTube, `@EventListener` của Spring, và cả RabbitMQ, Kafka đều bắt đầu từ ý này.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt "hỏi hoài" với "được báo", biết vì sao cách sau tốt hơn
- [x] Viết được Observer từ đầu: đăng ký, hủy đăng ký, thông báo
- [x] Tránh bốn cái bẫy thật: rò rỉ bộ nhớ, sửa danh sách khi đang duyệt, một người hỏng kéo cả nhóm, và chạy chậm
- [x] Dùng sự kiện của Spring bằng `@EventListener`
- [x] Phân biệt Observer với Publish/Subscribe qua RabbitMQ, Kafka

**Bản đồ bài học:**

```mermaid
mindmap
  root((Observer))
    Vấn đề
      Nơi phát phải biết hết nơi nhận
      Hỏi hoài tốn công
    Cách viết
      Đăng ký
      Hủy đăng ký
      Thông báo
    Bẫy
      Rò rỉ bộ nhớ
      Sửa khi đang duyệt
      Một người hỏng
      Chạy chậm
    Dùng thật
      EventListener của Spring
      Nút bấm giao diện
    Họ hàng
      RabbitMQ
      Kafka
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **nút chuông YouTube**. Bấm chuông là đăng ký, bấm lần nữa là hủy. Kênh không cần biết bạn là ai.
> 2. Khi dạy, cho một bạn làm "kênh", các bạn khác đưa mẩu giấy tên để đăng ký. Kênh có video mới thì đọc từng tên trong xấp giấy. Rút giấy lại là hủy. Cả lớp hiểu trong hai phút.
> 3. Phần viết được code chỉ là một nửa. Mục 4 (bốn cái bẫy) mới là phần phân biệt người đã làm thật.

> [!NOTE]
> **Kiến thức cần có trước:** [Interface](../../java-core/oop/08-interface.md), [List](../../java-core/collections/02-list.md), [Iterator](../../java-core/collections/17-iterator.md) cho mục 4.2.
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ có phần kết quả đều đã được biên dịch và chạy thật bằng JDK 21, ví dụ có Spring thì chạy với Spring Framework 7 (muốn tự chạy thì dán vào một project Spring Boot).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bài toán: nơi phát phải biết hết nơi nhận](#1-bài-toán-nơi-phát-phải-biết-hết-nơi-nhận)
2. [Viết Observer](#2-viết-observer)
3. [Cấu trúc và hai cách đưa tin](#3-cấu-trúc-và-hai-cách-đưa-tin)
4. [Bốn cái bẫy khi làm thật](#4-bốn-cái-bẫy-khi-làm-thật)
5. [Sự kiện trong Spring](#5-sự-kiện-trong-spring)
6. [Observer có sẵn trong Java](#6-observer-có-sẵn-trong-java)
7. [Khi nào dùng, khi nào không?](#7-khi-nào-dùng-khi-nào-không)
8. [Observer, Publish/Subscribe, RabbitMQ và Kafka](#8-observer-publishsubscribe-rabbitmq-và-kafka)
9. [Ví dụ tổng hợp: bảng tin nhỏ cho cả ứng dụng](#9-ví-dụ-tổng-hợp-bảng-tin-nhỏ-cho-cả-ứng-dụng)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn thích một kênh nấu ăn. Có hai cách để không bỏ lỡ video mới:

**Cách một, hỏi hoài.** Mười phút mở kênh ra xem một lần. Phần lớn lần mở là chẳng có gì mới. Rồi đúng lúc bạn ngủ thì kênh ra video. Một triệu người cùng làm vậy thì máy chủ mệt lắm.

**Cách hai, bấm chuông.** Kênh giữ một **danh sách** người đã bấm. Có video mới, nó đi một lượt qua danh sách và báo từng người. Không có gì thì không ai làm phiền ai. Chán thì bấm hủy.

![Bên trái ba người liên tục mở kênh ra hỏi, bên phải ba người đã đăng ký và kênh báo cho cả ba khi có video mới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/observer-story.png)

Điểm hay nhất: **kênh không cần biết** người đăng ký là ai, họ sẽ làm gì với thông báo. Người mở xem ngay, người lưu lại, người chuyển cho bạn. Có thêm người thứ một triệu lẻ một thì kênh cũng không phải sửa gì.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Subject (chủ đề)** | Nơi có chuyện xảy ra, giữ danh sách người đăng ký. Còn gọi là publisher | Kênh YouTube |
| **Observer (người quan sát)** | Nơi muốn được báo. Còn gọi là listener, subscriber | Người bấm chuông |
| **Subscribe / unsubscribe** | Đăng ký và hủy đăng ký | Bấm chuông, bấm lại để tắt |
| **Notify (thông báo)** | Đi qua danh sách, gọi từng người | Gửi thông báo |
| **Event (sự kiện)** | Gói thông tin về chuyện vừa xảy ra | "Kênh X vừa đăng video Y" |
| **Polling (hỏi hoài)** | Cứ một lúc lại hỏi có gì mới chưa | Mở kênh mỗi mười phút |
| **Callback** | Đoạn code đưa cho người khác, để họ gọi lại sau | Để lại số điện thoại: "có gì gọi em" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết được Observer, biết vì sao nơi phát không phải sửa |
| **Lần hai** | 4, 5, 7 | Tránh được bốn bẫy, dùng sự kiện của Spring |
| **Khi ôn phỏng vấn** | 6, 8 | Kể được Observer trong Java, phân biệt với RabbitMQ và Kafka |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bài toán: nơi phát phải biết hết nơi nhận

```java
class Stock {
    void decrease(String item) {
        System.out.println("  stock: -1 " + item);
    }
}

class Mail {
    void thank(String customer) {
        System.out.println("  mail: thank you " + customer);
    }
}

class OrderService {
    private final Stock stock = new Stock();
    private final Mail mail = new Mail();
    // tháng 2: thêm Points. Tháng 3: thêm Statistics. Tháng 4: thêm Chat...

    void place(String customer, String item) {
        System.out.println("order saved");
        stock.decrease(item);
        mail.thank(customer);
    }
}

public class Main {
    public static void main(String[] args) {
        new OrderService().place("An", "teapot");
    }
}
```

**Kết quả:**

```text
order saved
  stock: -1 teapot
  mail: thank you An
```

`OrderService` có một việc chính: **lưu đơn hàng**. Vậy mà:

- Cứ có bộ phận mới muốn biết "có đơn mới" là phải mở nó ra sửa.
- Nó dính vào mail, kho, điểm, thống kê. Muốn test lưu đơn phải có đủ mọi thứ.
- Mail bị lỗi thì **đặt hàng cũng lỗi theo**, dù hai chuyện chẳng liên quan.

Để ý: những thứ được gọi sau "order saved" đều là **phản ứng**. Đơn hàng không cần kết quả của chúng. Đó là dấu hiệu của Observer.

---

## 2. Viết Observer

### 2.1. Ba phần

1. Một interface cho người muốn nghe.
2. Nơi phát giữ **danh sách** người nghe, có `subscribe` và `unsubscribe`.
3. Có chuyện thì duyệt danh sách, gọi từng người.

```java
import java.util.ArrayList;
import java.util.List;

interface OrderListener {                                      // Observer
    void onOrderPlaced(String customer, String item);
}

class OrderService {                                           // Subject
    private final List<OrderListener> listeners = new ArrayList<>();

    void subscribe(OrderListener listener) {
        listeners.add(listener);
    }

    void unsubscribe(OrderListener listener) {
        listeners.remove(listener);
    }

    void place(String customer, String item) {
        System.out.println("order saved: " + item);            // việc chính
        for (OrderListener listener : listeners) {             // rồi báo cho ai quan tâm
            listener.onOrderPlaced(customer, item);
        }
    }
}

class Stock implements OrderListener {
    public void onOrderPlaced(String customer, String item) {
        System.out.println("  stock: -1 " + item);
    }
}

class Mail implements OrderListener {
    public void onOrderPlaced(String customer, String item) {
        System.out.println("  mail: thank you " + customer);
    }
}

public class Main {
    public static void main(String[] args) {
        OrderService orders = new OrderService();
        Mail mail = new Mail();
        orders.subscribe(new Stock());
        orders.subscribe(mail);
        orders.subscribe((customer, item) -> System.out.println("  points: +10 for " + customer));  // lambda cũng được

        orders.place("An", "teapot");

        orders.unsubscribe(mail);                              // từ giờ không gửi mail nữa
        orders.place("Binh", "cup");
    }
}
```

**Kết quả:**

```text
order saved: teapot
  stock: -1 teapot
  mail: thank you An
  points: +10 for An
order saved: cup
  stock: -1 cup
  points: +10 for Binh
```

Thêm tích điểm mà `OrderService` **không đổi một chữ**. Lớp này không biết có `Stock`, `Mail` hay tích điểm. Nó chỉ biết "có mấy người muốn nghe".

### 2.2. Đi theo từng dòng

```mermaid
sequenceDiagram
    participant M as main
    participant O as OrderService
    participant S as Stock
    participant E as Mail
    M->>O: subscribe(stock)
    M->>O: subscribe(mail)
    Note over O: danh sách: stock, mail
    M->>O: place("An", "teapot")
    Note over O: lưu đơn
    O->>S: onOrderPlaced
    O->>E: onOrderPlaced
    O-->>M: xong
```

**Đọc hình:** mũi tên lúc đăng ký đi **vào** `OrderService`. Lúc có chuyện thì mũi tên đi **ra**. Người nghe tự tìm tới, nơi phát không đi tìm ai.

---

## 3. Cấu trúc và hai cách đưa tin

### 3.1. Sơ đồ

```mermaid
classDiagram
    direction LR
    class OrderService {
        -List listeners
        +subscribe(OrderListener)
        +unsubscribe(OrderListener)
        +place(customer, item)
    }
    class OrderListener {
        <<interface>>
        +onOrderPlaced(customer, item)
    }
    OrderService o--> "0..*" OrderListener : báo tin
    OrderListener <|.. Stock
    OrderListener <|.. Mail
```

`"0..*"` nghĩa là "từ không tới nhiều": không có ai nghe thì vẫn chạy bình thường.

### 3.2. Đưa luôn (push) hay để tự lấy (pull)?

| | Push | Pull |
| :--- | :--- | :--- |
| Cách làm | Đưa sẵn dữ liệu trong lời báo | Chỉ báo "có thay đổi", ai cần gì tự hỏi lại |
| Ví dụ | `onOrderPlaced("An", "teapot")` | `onChanged(orderService)` rồi gọi `getLastOrder()` |
| Hay | Người nghe không cần biết nơi phát | Người nghe lấy đúng thứ cần |
| Dở | Thêm dữ liệu là đổi interface | Người nghe lại dính vào nơi phát; lúc hỏi lại thì dữ liệu có thể đã đổi |

**Cách nên dùng:** push, nhưng gói dữ liệu vào **một** đối tượng sự kiện:

```java
record OrderPlaced(String orderId, String customer, String item) {
}

interface OrderListener {
    void on(OrderPlaced event);              // mai thêm trường vào record, interface không đổi
}
```

Tên sự kiện dùng thì **quá khứ** (`OrderPlaced`, không phải `PlaceOrder`), vì nó kể chuyện **đã** xảy ra. Người nghe không có quyền bảo "thôi đừng đặt nữa".

---

## 4. Bốn cái bẫy khi làm thật

### 4.1. Quên hủy đăng ký: rò rỉ bộ nhớ

Nơi phát giữ tham chiếu tới mọi người nghe. Quên hủy thì bộ dọn rác **không được phép** dọn họ, dù không ai dùng nữa:

```java
import java.util.ArrayList;
import java.util.List;

class PriceFeed {                                              // sống suốt chương trình
    private final List<Runnable> listeners = new ArrayList<>();

    void subscribe(Runnable listener) {
        listeners.add(listener);
    }

    void unsubscribe(Runnable listener) {
        listeners.remove(listener);
    }

    int size() {
        return listeners.size();
    }
}

class ChartScreen implements AutoCloseable {
    private final byte[] pixels = new byte[1_000_000];         // mỗi màn hình tốn 1 MB
    private final PriceFeed feed;
    private final Runnable listener = this::redraw;            // giữ lại để còn hủy

    ChartScreen(PriceFeed feed) {
        this.feed = feed;
        feed.subscribe(listener);
    }

    void redraw() {
        pixels[0]++;
    }

    @Override
    public void close() {
        feed.unsubscribe(listener);
    }
}

public class Main {
    public static void main(String[] args) {
        PriceFeed feed = new PriceFeed();
        for (int i = 0; i < 100; i++) {
            new ChartScreen(feed);                             // mở rồi bỏ đó, quên close
        }
        System.out.println("still held after forgetting: " + feed.size());

        PriceFeed good = new PriceFeed();
        for (int i = 0; i < 100; i++) {
            try (ChartScreen screen = new ChartScreen(good)) { // tự gọi close khi ra khỏi khối
                screen.redraw();
            }
        }
        System.out.println("still held after closing:    " + good.size());
    }
}
```

**Kết quả:**

```text
still held after forgetting: 100
still held after closing:    0
```

Một trăm màn hình đã đóng vẫn bị giữ, tức là khoảng 100 MB không dọn được ([bài rò rỉ bộ nhớ](../../java-core/jvm/05-memory-leaks.md)).

> **Một bẫy nhỏ trong bẫy này:** `unsubscribe(this::redraw)` **không** hủy được gì. Mỗi lần viết `this::redraw` là một đối tượng mới, không bằng cái đã đăng ký. Phải giữ nó trong một biến như trên.

### 4.2. Hủy đăng ký ngay trong lúc được báo

Người nghe chỉ muốn nghe **một lần**, nên vừa nghe xong là tự hủy. Nhưng lúc đó nơi phát đang duyệt danh sách:

```java
import java.util.ArrayList;
import java.util.ConcurrentModificationException;
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

interface Listener {
    void on(String event);
}

class Channel {
    private final List<Listener> listeners;

    Channel(List<Listener> storage) {
        this.listeners = storage;
    }

    void subscribe(Listener l) {
        listeners.add(l);
    }

    void unsubscribe(Listener l) {
        listeners.remove(l);
    }

    void publish(String event) {
        for (Listener l : listeners) {
            l.on(event);
        }
    }
}

public class Main {
    static void test(String name, Channel channel) {
        channel.subscribe(new Listener() {
            public void on(String event) {
                System.out.println("  once: " + event);
                channel.unsubscribe(this);                      // sửa danh sách khi đang bị duyệt
            }
        });
        channel.subscribe(event -> System.out.println("  second: " + event));
        channel.subscribe(event -> System.out.println("  third: " + event));
        System.out.println(name);
        try {
            channel.publish("hello");
            channel.publish("again");
        } catch (ConcurrentModificationException e) {
            System.out.println("  crashed: " + e.getClass().getSimpleName());
        }
    }

    public static void main(String[] args) {
        test("ArrayList:", new Channel(new ArrayList<>()));
        test("CopyOnWriteArrayList:", new Channel(new CopyOnWriteArrayList<>()));
    }
}
```

**Kết quả:**

```text
ArrayList:
  once: hello
  crashed: ConcurrentModificationException
CopyOnWriteArrayList:
  once: hello
  second: hello
  third: hello
  second: again
  third: again
```

`CopyOnWriteArrayList` mỗi lần thêm, bớt thì chép ra một danh sách mới, còn vòng lặp đang chạy vẫn đi trên bản cũ. Nó còn an toàn với nhiều luồng. Danh sách người nghe ít đổi mà duyệt nhiều, nên cái giá chép lại không đáng kể. **Đây là lựa chọn mặc định cho danh sách listener.**

### 4.3. Một người hỏng, cả nhóm không được báo

Người nghe thứ hai ném exception thì vòng lặp dừng, người thứ ba không bao giờ được báo, và lỗi còn bay ngược về `place()` làm hỏng cả việc đặt hàng. Bọc riêng từng người:

```java
import java.util.List;
import java.util.function.Consumer;

public class Main {
    static void publish(String event, List<Consumer<String>> listeners) {
        for (Consumer<String> listener : listeners) {
            try {
                listener.accept(event);
            } catch (RuntimeException e) {                      // người này hỏng thì ghi lại, báo tiếp người sau
                System.out.println("  LOG listener failed: " + e.getMessage());
            }
        }
    }

    public static void main(String[] args) {
        publish("order #1", List.of(
                e -> System.out.println("  stock got " + e),
                e -> {
                    throw new IllegalStateException("mail server is down");
                },
                e -> System.out.println("  points got " + e)));
        System.out.println("order still ok");
    }
}
```

**Kết quả:**

```text
  stock got order #1
  LOG listener failed: mail server is down
  points got order #1
order still ok
```

> Không phải lúc nào cũng nên nuốt lỗi như vậy. Nếu trừ kho thất bại thì đơn hàng **phải** thất bại theo. Việc như thế không phải "phản ứng phụ", nên gọi thẳng trong service, đừng đưa vào Observer.

### 4.4. Người nghe chậm làm nơi phát chậm theo

Lời báo mặc định là **đồng bộ**: `place()` phải chờ mọi người nghe chạy xong. Gửi mail mất 2 giây thì khách chờ thêm 2 giây. Đưa việc đó sang luồng khác:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    static void slowMail(String customer) {
        try {
            Thread.sleep(200);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        System.out.println("  mail sent to " + customer);
    }

    public static void main(String[] args) {
        try (ExecutorService background = Executors.newFixedThreadPool(2)) {
            System.out.println("order saved");
            background.execute(() -> slowMail("An"));          // giao việc rồi đi tiếp
            System.out.println("customer sees: thank you!");
        }                                                      // ra khỏi khối: chờ việc còn lại xong
    }
}
```

**Kết quả:**

```text
order saved
customer sees: thank you!
  mail sent to An
```

Cái giá: việc chạy nền mà chương trình tắt ngang thì **mất**. Thông báo quan trọng cần được cất ở nơi bền hơn, xem mục 8.

---

## 5. Sự kiện trong Spring

Spring có sẵn một "bảng tin" chung cho cả ứng dụng. Nơi phát chỉ cần `publishEvent(...)`. Ai muốn nghe thì viết một phương thức, gắn `@EventListener`, tham số là loại sự kiện muốn nghe:

```java
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.event.EventListener;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;

record OrderPlaced(String customer, String item) {              // sự kiện: một record bình thường
}

@Component
class OrderService {
    private final ApplicationEventPublisher events;

    OrderService(ApplicationEventPublisher events) {
        this.events = events;
    }

    void place(String customer, String item) {
        System.out.println("order saved");
        events.publishEvent(new OrderPlaced(customer, item));   // không biết ai đang nghe
        System.out.println("place() finished");
    }
}

@Component
class StockListener {
    @Order(1)
    @EventListener
    void on(OrderPlaced event) {
        System.out.println("  stock: -1 " + event.item());
    }
}

@Component
class MailListener {
    @Order(2)
    @EventListener
    void on(OrderPlaced event) {
        System.out.println("  mail: thank you " + event.customer());
    }
}

public class Main {
    public static void main(String[] args) {
        try (var spring = new AnnotationConfigApplicationContext(
                OrderService.class, StockListener.class, MailListener.class)) {
            spring.getBean(OrderService.class).place("An", "teapot");
        }
    }
}
```

**Kết quả:**

```text
order saved
  stock: -1 teapot
  mail: thank you An
place() finished
```

Không còn `subscribe` hay danh sách nào phải tự viết. Ba điều phải biết:

| Điều | Chi tiết |
| :--- | :--- |
| **Mặc định là đồng bộ** | `place() finished` in ra **sau** khi mọi listener xong. Muốn chạy nền thì thêm `@Async` (và bật `@EnableAsync`) |
| **Lỗi bay ngược về** | Listener ném lỗi thì `publishEvent` cũng ném, và có thể làm transaction bị hủy |
| **Gửi mail trước khi lưu thật** | `@EventListener` chạy khi transaction **chưa commit**. Lỡ sau đó bị hủy thì khách nhận mail cho một đơn không tồn tại. Dùng `@TransactionalEventListener`, mặc định nó chờ commit xong mới chạy |

---

## 6. Observer có sẵn trong Java

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Nơi | Subject | Observer |
| :--- | :--- | :--- |
| Giao diện Swing | `button.addActionListener(...)` | Lambda chạy khi bấm nút |
| JavaBeans | `PropertyChangeSupport` | `PropertyChangeListener` |
| Dòng dữ liệu bất đồng bộ | `Flow.Publisher` | `Flow.Subscriber` |
| Lập trình bất đồng bộ | `CompletableFuture` | Lambda trong `thenAccept` |

Dùng thử `PropertyChangeSupport`, có sẵn việc giữ danh sách và gửi cả giá trị cũ lẫn mới:

```java
import java.beans.PropertyChangeListener;
import java.beans.PropertyChangeSupport;

class Thermostat {
    private final PropertyChangeSupport support = new PropertyChangeSupport(this);
    private int degrees = 25;

    void addListener(PropertyChangeListener listener) {
        support.addPropertyChangeListener(listener);
    }

    void set(int value) {
        int old = degrees;
        degrees = value;
        support.firePropertyChange("degrees", old, value);      // bằng nhau thì nó tự không báo
    }
}

public class Main {
    public static void main(String[] args) {
        Thermostat thermostat = new Thermostat();
        thermostat.addListener(e -> System.out.println(e.getPropertyName() + ": " + e.getOldValue() + " -> " + e.getNewValue()));
        thermostat.set(27);
        thermostat.set(27);
        thermostat.set(22);
    }
}
```

**Kết quả:**

```text
degrees: 25 -> 27
degrees: 27 -> 22
```

Đặt 27 hai lần mà chỉ báo một lần, vì lần sau không có gì thay đổi.

> **Đừng dùng `java.util.Observer` và `java.util.Observable`.** Tên thì đúng pattern, nhưng chúng đã bị đánh dấu lỗi thời từ Java 9: `Observable` là lớp chứ không phải interface nên tốn suất kế thừa, và dữ liệu truyền đi chỉ là `Object`.

---

## 7. Khi nào dùng, khi nào không?

| Nên dùng | Không nên |
| :--- | :--- |
| Một chuyện xảy ra, **nhiều nơi** cần phản ứng | Chỉ có một nơi, và sẽ mãi như vậy: gọi thẳng |
| Danh sách nơi phản ứng hay thay đổi | Nơi phát **cần kết quả** của nơi nhận |
| Nơi phản ứng hỏng thì việc chính vẫn nên thành công | Các bước phải đúng thứ tự, bước sau cần bước trước: dùng [Facade](../structural/03-facade.md) |
| Hai phần của hệ thống không nên biết nhau | |

**Được gì:** nơi phát và nơi nhận không dính nhau; thêm người nghe không sửa code cũ.

**Mất gì:**

- **Khó lần theo.** Đọc `publishEvent(...)` không biết chuyện gì sẽ xảy ra. Phải tìm xem ai nghe loại sự kiện đó.
- **Dễ thành chuỗi domino.** A báo B, B phát sự kiện báo C, C lại báo A. Vòng lặp vô tận.
- Thứ tự người nghe thường không nên dựa vào.

---

## 8. Observer, Publish/Subscribe, RabbitMQ và Kafka

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Cùng một ý tưởng, ở ba quy mô:

![Ba quy mô của cùng một ý tưởng: gọi trực tiếp trong một lớp, bảng tin chung trong một ứng dụng, và máy chủ tin nhắn giữa nhiều ứng dụng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/design-patterns/observer-scale.png)

| | Observer | Sự kiện của Spring | RabbitMQ, Kafka |
| :--- | :--- | :--- | :--- |
| Phạm vi | Trong một chương trình | Trong một ứng dụng | **Giữa nhiều** ứng dụng, nhiều máy |
| Nơi phát có giữ danh sách không? | Có | Không, Spring giữ | Không, máy chủ tin nhắn giữ |
| Tắt máy thì tin còn không? | Mất | Mất | **Còn**, nếu cấu hình lưu |
| Người nhận đang tắt thì sao? | Không nhận được | Không nhận được | Bật lên nhận sau |
| Cái giá | Rất nhẹ | Rất nhẹ | Phải nuôi thêm một hệ thống |

Kiểu có **người trung gian** giữ danh sách (hai cột sau) thường được gọi là **Publish/Subscribe**. Khác biệt chính với Observer thuần là: hai bên không hề biết nhau, chỉ biết người trung gian.

Đi từ trái sang phải khi thật sự cần. Rất nhiều ứng dụng sống tốt với cột giữa. Học tiếp ở bài [RabbitMQ](../../spring-boot/advanced/01-rabbitmq.md) và [Kafka](../../spring-boot/advanced/02-kafka.md).

---

## 9. Ví dụ tổng hợp: bảng tin nhỏ cho cả ứng dụng

Viết một `EventBus` tí hon có đủ những gì đã học: nghe theo **loại** sự kiện, hủy dễ dàng, một người hỏng không ảnh hưởng người khác, và an toàn khi hủy giữa lúc phát.

```java
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.function.Consumer;

record OrderPlaced(String id, int amount) {
}

record OrderCancelled(String id, String reason) {
}

class EventBus {
    interface Subscription extends AutoCloseable {                // cầm cái này để hủy
        @Override
        void close();
    }

    private final Map<Class<?>, List<Consumer<Object>>> listeners = new ConcurrentHashMap<>();

    <E> Subscription subscribe(Class<E> type, Consumer<E> listener) {
        Consumer<Object> wrapped = event -> listener.accept(type.cast(event));
        listeners.computeIfAbsent(type, t -> new CopyOnWriteArrayList<>()).add(wrapped);
        return () -> listeners.get(type).remove(wrapped);         // gói sẵn cách hủy, không thể nhầm
    }

    void publish(Object event) {
        for (Consumer<Object> listener : listeners.getOrDefault(event.getClass(), List.of())) {
            try {
                listener.accept(event);
            } catch (RuntimeException e) {
                System.out.println("  LOG: listener failed on " + event + ": " + e.getMessage());
            }
        }
    }
}

public class Main {
    public static void main(String[] args) {
        EventBus bus = new EventBus();
        int[] revenue = {0};

        bus.subscribe(OrderPlaced.class, e -> revenue[0] += e.amount());
        bus.subscribe(OrderPlaced.class, e -> {
            if (e.amount() > 1_000) {
                throw new IllegalStateException("printer out of paper");
            }
            System.out.println("  print bill " + e.id());
        });
        EventBus.Subscription vip = bus.subscribe(OrderPlaced.class, e -> System.out.println("  tell the boss about " + e.id()));
        bus.subscribe(OrderCancelled.class, e -> System.out.println("  refund " + e.id() + " because " + e.reason()));

        System.out.println("order A:");
        bus.publish(new OrderPlaced("A", 300));
        System.out.println("order B:");
        bus.publish(new OrderPlaced("B", 5_000));

        vip.close();                                              // sếp đi nghỉ mát
        System.out.println("order C:");
        bus.publish(new OrderPlaced("C", 200));
        System.out.println("cancel A:");
        bus.publish(new OrderCancelled("A", "changed mind"));
        System.out.println("revenue seen: " + revenue[0]);
    }
}
```

**Kết quả:**

```text
order A:
  print bill A
  tell the boss about A
order B:
  LOG: listener failed on OrderPlaced[id=B, amount=5000]: printer out of paper
  tell the boss about B
order C:
  print bill C
cancel A:
  refund A because changed mind
revenue seen: 5500
```

- `subscribe` trả về **tấm vé** để hủy. Không cần giữ lại lambda, tránh được bẫy nhỏ ở mục 4.1.
- Máy in hết giấy ở đơn B, nhưng sếp vẫn được báo và doanh thu vẫn cộng đủ.
- Mỗi loại sự kiện một danh sách, nên người nghe đơn hủy không bị làm phiền bởi đơn đặt.

---

## 10. Đoán kết quả

### 10.1. Đăng ký hai lần

Cùng một listener gọi `subscribe` hai lần trên lớp `OrderService` ở mục 2. Đặt một đơn thì nó được báo mấy lần?

<details>
<summary><b>Xem đáp án</b></summary>

**Hai lần.** `ArrayList` cho phép trùng. Hậu quả thật: khách nhận hai lá mail. Muốn tránh thì dùng `Set` (như `CopyOnWriteArraySet`), hoặc kiểm tra trước khi thêm.

</details>

### 10.2. Đăng ký muộn

Người nghe đăng ký **sau khi** đơn hàng thứ nhất đã đặt. Người đó có biết về đơn thứ nhất không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** Observer chỉ báo chuyện xảy ra từ lúc đăng ký trở đi, giống như bấm chuông hôm nay thì không nhận thông báo của video tuần trước. Kafka thì khác: tin được lưu lại nên người tới sau vẫn đọc được tin cũ.

</details>

### 10.3. Có nên dùng sự kiện không?

Khi đặt hàng, phải kiểm tra tồn kho, hết hàng thì **không cho đặt**. Bạn định phát sự kiện `OrderPlacing` để kho kiểm tra. Có ổn không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không ổn.** Việc đặt hàng cần **câu trả lời** của kho mới đi tiếp được. Đó là gọi và chờ kết quả, không phải thông báo. Hãy gọi thẳng `inventory.reserve(...)`. Chỉ phát sự kiện cho những việc xảy ra **sau** khi đơn đã đặt xong.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên hủy đăng ký | Rò rỉ bộ nhớ, và người nghe "ma" vẫn chạy |
| 2 | `unsubscribe(x -> ...)` với lambda viết mới | Không hủy được gì. Giữ biến, hoặc trả về vé hủy |
| 3 | Dùng `ArrayList` mà người nghe tự hủy giữa chừng | `ConcurrentModificationException`. Dùng `CopyOnWriteArrayList` |
| 4 | Không bọc lỗi từng người nghe | Một người hỏng, những người sau không được báo |
| 5 | Người nghe làm việc nặng ngay trong lời báo | Nơi phát chậm theo. Đưa sang luồng khác |
| 6 | Dùng sự kiện cho việc cần kết quả | Luồng xử lý rối. Gọi thẳng |
| 7 | Gửi mail trong `@EventListener` khi transaction chưa commit | Mail cho đơn không tồn tại. Dùng `@TransactionalEventListener` |
| 8 | Người nghe lại phát ra chính sự kiện đó | Vòng lặp vô tận, tràn stack |
| 9 | Dùng `java.util.Observable` | Đã lỗi thời. Tự viết hoặc dùng `PropertyChangeSupport` |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Observer:** một nơi thay đổi, mọi nơi đã đăng ký tự được báo.
> - **Ba phần:** interface người nghe, danh sách người nghe, vòng lặp báo tin.
> - Nơi phát **không biết** ai đang nghe. Thêm người nghe không sửa nơi phát.
> - **Sự kiện** nên là một `record`, đặt tên thì quá khứ: `OrderPlaced`.
> - **Bốn bẫy:** quên hủy, sửa danh sách khi đang duyệt, một người hỏng kéo cả nhóm, người nghe chậm.
> - **Spring:** `publishEvent` và `@EventListener`, mặc định đồng bộ. Việc cần chờ commit thì dùng `@TransactionalEventListener`.
> - Cần giữa nhiều ứng dụng, hoặc không được mất tin: **RabbitMQ, Kafka**.

**Trả lời phỏng vấn trong 30 giây:** *"Observer cho phép một đối tượng thông báo tới nhiều đối tượng khác khi có sự kiện, mà không cần biết họ là ai. Người quan tâm tự đăng ký, nơi phát chỉ duyệt danh sách và gọi. Em dùng khi một việc xảy ra kéo theo nhiều phản ứng phụ, như đặt hàng xong thì gửi mail và tích điểm. Trong Spring em dùng ApplicationEventPublisher với @EventListener. Cần chú ý hủy đăng ký để không rò rỉ bộ nhớ, và nhớ rằng mặc định nó chạy đồng bộ."*

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Trạm thời tiết

Viết `WeatherStation` có `subscribe` và `setTemperature(int)`. Hai người nghe: màn hình in `now 31`, và cảnh báo in `HOT!` khi trên 35.

<details>
<summary><b>Gợi ý</b></summary>

Dùng luôn `IntConsumer` của Java làm interface người nghe.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.function.IntConsumer;

class WeatherStation {
    private final List<IntConsumer> listeners = new CopyOnWriteArrayList<>();

    void subscribe(IntConsumer listener) {
        listeners.add(listener);
    }

    void setTemperature(int degrees) {
        listeners.forEach(l -> l.accept(degrees));
    }
}

public class Main {
    public static void main(String[] args) {
        WeatherStation station = new WeatherStation();
        station.subscribe(t -> System.out.println("now " + t));
        station.subscribe(t -> {
            if (t > 35) {
                System.out.println("HOT!");
            }
        });
        station.setTemperature(31);
        station.setTemperature(37);
    }
}
```

**Kết quả:**

```text
now 31
now 37
HOT!
```

</details>

### 13.2. Vừa: Chỉ báo khi thật sự đổi

Giá cổ phiếu cập nhật mỗi giây nhưng nhiều khi không đổi. Viết `Stock` chỉ báo khi giá **khác** lần trước, và gửi cả giá cũ lẫn mới. Có người nghe chỉ quan tâm khi giá đổi từ 5% trở lên.

<details>
<summary><b>Gợi ý</b></summary>

Dùng `record PriceChanged(String code, int from, int to)`. Phần lọc 5% nằm ở người nghe, không nằm ở nơi phát.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.function.Consumer;

record PriceChanged(String code, int from, int to) {
    double percent() {
        return (to - from) * 100.0 / from;
    }
}

class Stock {
    private final String code;
    private final List<Consumer<PriceChanged>> listeners = new CopyOnWriteArrayList<>();
    private int price;

    Stock(String code, int price) {
        this.code = code;
        this.price = price;
    }

    void subscribe(Consumer<PriceChanged> listener) {
        listeners.add(listener);
    }

    void update(int newPrice) {
        if (newPrice == price) {
            return;                                               // không có gì mới, đừng làm phiền
        }
        PriceChanged event = new PriceChanged(code, price, newPrice);
        price = newPrice;                                         // cập nhật xong rồi mới báo
        listeners.forEach(l -> l.accept(event));
    }
}

public class Main {
    public static void main(String[] args) {
        Stock stock = new Stock("ABC", 100);
        stock.subscribe(e -> System.out.println(e.code() + " " + e.from() + " -> " + e.to()));
        stock.subscribe(e -> {
            if (Math.abs(e.percent()) >= 5) {
                System.out.printf("  ALERT %+.1f%%%n", e.percent());
            }
        });
        for (int price : new int[]{100, 102, 102, 110, 99}) {
            stock.update(price);
        }
    }
}
```

**Kết quả:**

```text
ABC 100 -> 102
ABC 102 -> 110
  ALERT +7.8%
ABC 110 -> 99
  ALERT -10.0%
```

Phải **cập nhật trước, báo sau**. Làm ngược lại thì người nghe nào hỏi lại nơi phát sẽ thấy giá cũ.

</details>

### 13.3. Khó: Ngắt vòng lặp

Hai ô nhập: độ C và độ F. Đổi ô này thì ô kia tự đổi theo. Nối hai ô bằng Observer, và làm sao để chúng không báo qua báo lại mãi mãi.

<details>
<summary><b>Gợi ý</b></summary>

Vòng lặp tự dừng nếu mỗi ô **chỉ báo khi giá trị thật sự đổi**. Đổi qua đổi lại số lẻ có thể lệch một chút, nên hãy làm tròn.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.function.IntConsumer;

class Field {
    private final String name;
    private final List<IntConsumer> listeners = new CopyOnWriteArrayList<>();
    private int value;

    Field(String name) {
        this.name = name;
    }

    void onChange(IntConsumer listener) {
        listeners.add(listener);
    }

    void set(int newValue) {
        if (newValue == value) {
            System.out.println("  " + name + " is already " + value + ", stop");      // chốt chặn vòng lặp
            return;
        }
        value = newValue;
        System.out.println("  " + name + " = " + value);
        listeners.forEach(l -> l.accept(value));
    }
}

public class Main {
    public static void main(String[] args) {
        Field celsius = new Field("C");
        Field fahrenheit = new Field("F");
        celsius.onChange(c -> fahrenheit.set((int) Math.round(c * 9 / 5.0 + 32)));
        fahrenheit.onChange(f -> celsius.set((int) Math.round((f - 32) * 5 / 9.0)));

        System.out.println("user types C = 100");
        celsius.set(100);
        System.out.println("user types F = 50");
        fahrenheit.set(50);
    }
}
```

**Kết quả:**

```text
user types C = 100
  C = 100
  F = 212
  C is already 100, stop
user types F = 50
  F = 50
  C = 10
  F is already 50, stop
```

C báo F, F báo lại C, C thấy không có gì mới nên dừng. Bỏ dòng `if` đi thì hai ô gọi nhau tới khi tràn stack.

</details>

---

## 14. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Observer là gì?</summary>

Là pattern cho một đối tượng tự động báo cho mọi đối tượng đã đăng ký khi có chuyện xảy ra, mà không cần biết họ là ai.

</details>

<details>
<summary><b>Câu 2:</b> Ví Observer với thứ gì ngoài đời?</summary>

Nút chuông YouTube: bấm để đăng ký, có video mới thì được báo, chán thì tắt.

</details>

<details>
<summary><b>Câu 3:</b> Polling là gì, dở ở đâu?</summary>

Là cứ một lúc lại hỏi có gì mới không. Tốn công vì phần lớn lần hỏi không có gì, và vẫn biết trễ.

</details>

<details>
<summary><b>Câu 4:</b> Hai vai chính trong Observer là gì?</summary>

Subject là nơi có chuyện xảy ra và giữ danh sách, Observer là nơi muốn được báo.

</details>

<details>
<summary><b>Câu 5:</b> Subject cần có những phương thức nào?</summary>

Đăng ký, hủy đăng ký, và một chỗ duyệt danh sách để thông báo.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao thêm người nghe mới không phải sửa Subject?</summary>

Vì Subject chỉ biết interface người nghe và duyệt danh sách, không nhắc tới lớp cụ thể nào.

</details>

<details>
<summary><b>Câu 7:</b> Không có ai đăng ký thì Subject chạy thế nào?</summary>

Bình thường, danh sách rỗng nên vòng lặp không làm gì.

</details>

### Đưa tin

<details>
<summary><b>Câu 8:</b> Push và pull khác nhau thế nào?</summary>

Push đưa sẵn dữ liệu trong lời báo. Pull chỉ báo có thay đổi, người nghe tự hỏi lại thứ mình cần.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao nên gói dữ liệu vào một đối tượng sự kiện?</summary>

Thêm thông tin mới chỉ cần thêm trường vào đối tượng đó, không phải đổi interface người nghe.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao tên sự kiện nên ở thì quá khứ?</summary>

Vì nó kể chuyện đã xảy ra, như `OrderPlaced`, chứ không phải một mệnh lệnh.

</details>

<details>
<summary><b>Câu 11:</b> Nên cập nhật dữ liệu trước hay thông báo trước?</summary>

Cập nhật trước, để người nghe nào hỏi lại sẽ thấy giá trị mới.

</details>

### Bẫy

<details>
<summary><b>Câu 12:</b> Vì sao quên hủy đăng ký gây rò rỉ bộ nhớ?</summary>

Subject vẫn giữ tham chiếu tới người nghe, nên bộ dọn rác không dọn được dù không ai dùng nữa.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao <code>unsubscribe(this::redraw)</code> không có tác dụng?</summary>

Mỗi lần viết `this::redraw` tạo ra một đối tượng khác, không trùng với cái đã đăng ký. Phải giữ lại trong biến.

</details>

<details>
<summary><b>Câu 14:</b> Người nghe tự hủy trong lúc được báo thì gặp lỗi gì với <code>ArrayList</code>?</summary>

`ConcurrentModificationException`, vì danh sách bị sửa trong khi đang duyệt.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao <code>CopyOnWriteArrayList</code> hợp để giữ người nghe?</summary>

Vòng lặp đi trên bản cũ nên thêm bớt lúc đang duyệt không sao, an toàn với nhiều luồng, và danh sách này ít khi thay đổi.

</details>

<details>
<summary><b>Câu 16:</b> Một người nghe ném exception thì chuyện gì xảy ra nếu không xử lý?</summary>

Vòng lặp dừng, những người sau không được báo, và lỗi bay về nơi phát.

</details>

<details>
<summary><b>Câu 17:</b> Người nghe chạy chậm ảnh hưởng thế nào?</summary>

Nơi phát phải chờ, vì lời báo mặc định là đồng bộ. Việc nặng nên đưa sang luồng khác.

</details>

<details>
<summary><b>Câu 18:</b> Đăng ký cùng một người nghe hai lần thì sao?</summary>

Bị báo hai lần, nếu danh sách cho phép trùng.

</details>

<details>
<summary><b>Câu 19:</b> Làm sao tránh hai bên báo qua báo lại vô tận?</summary>

Chỉ báo khi giá trị thật sự thay đổi.

</details>

### Trong Spring và Java

<details>
<summary><b>Câu 20:</b> Trong Spring phát sự kiện bằng gì và nghe bằng gì?</summary>

Phát bằng `ApplicationEventPublisher.publishEvent(...)`, nghe bằng phương thức có `@EventListener`.

</details>

<details>
<summary><b>Câu 21:</b> <code>@EventListener</code> mặc định chạy đồng bộ hay bất đồng bộ?</summary>

Đồng bộ, trên cùng luồng với nơi phát. Muốn chạy nền thì thêm `@Async`.

</details>

<details>
<summary><b>Câu 22:</b> <code>@TransactionalEventListener</code> giải quyết chuyện gì?</summary>

Mặc định nó chờ transaction commit xong mới chạy, tránh gửi mail cho đơn hàng bị hủy.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao không nên dùng <code>java.util.Observable</code>?</summary>

Đã lỗi thời từ Java 9, là lớp nên tốn suất kế thừa, và dữ liệu truyền đi không có kiểu rõ ràng.

</details>

<details>
<summary><b>Câu 24:</b> Kể một Observer có sẵn trong Java.</summary>

`addActionListener` của nút bấm Swing, `PropertyChangeListener`, hoặc `Flow.Subscriber`.

</details>

### So sánh và đánh giá

<details>
<summary><b>Câu 25:</b> Observer khác Publish/Subscribe ở điểm nào?</summary>

Observer thì nơi phát tự giữ danh sách người nghe. Publish/Subscribe có người trung gian, hai bên không biết nhau.

</details>

<details>
<summary><b>Câu 26:</b> Khi nào cần RabbitMQ hay Kafka thay vì Observer?</summary>

Khi báo tin giữa nhiều ứng dụng, hoặc khi không được mất tin dù có bên đang tắt.

</details>

<details>
<summary><b>Câu 27:</b> Khi nào không nên dùng Observer?</summary>

Khi nơi phát cần kết quả của nơi nhận, hoặc các bước phải chạy đúng thứ tự.

</details>

<details>
<summary><b>Câu 28:</b> Trừ kho thất bại thì đơn phải hủy. Có nên để kho nghe sự kiện không?</summary>

Không. Đó là một bước bắt buộc của việc đặt hàng, nên gọi thẳng và xử lý lỗi.

</details>

<details>
<summary><b>Câu 29:</b> Nhược điểm lớn nhất của Observer là gì?</summary>

Khó lần theo luồng chạy, vì đọc nơi phát không biết những gì sẽ xảy ra sau đó.

</details>

<details>
<summary><b>Câu 30:</b> Observer khác Strategy ở điểm nào?</summary>

Strategy là một nơi nhờ một cách làm và dùng kết quả. Observer là một nơi báo cho nhiều nơi và không cần kết quả.

</details>

---

| [« Bài 1: Strategy](./01-strategy.md) | [Về đầu trang](#bài-2-observer-có-gì-mới-thì-báo-cho-tôi) | [Bài 3: Template Method »](./03-template-method.md) |
| :--- | :---: | ---: |
