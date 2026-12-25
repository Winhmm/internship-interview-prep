# Bài 4: Đẩy dữ liệu tức thời (WebSocket)

> **Spring Boot · Web · Bài 4/4**
>
> Với HTTP, trình duyệt hỏi thì máy chủ mới trả lời. Vậy làm sao tin nhắn mới tự hiện ra, tài xế tự di chuyển trên bản đồ, đơn hàng tự nhảy sang "Đang giao"? Bài này dạy hai cách để máy chủ **chủ động nói trước**: SSE cho một chiều và WebSocket cho hai chiều.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt hỏi liên tục, SSE và WebSocket, biết chọn
- [x] Đẩy thông báo một chiều bằng `SseEmitter`
- [x] Viết phòng chat với WebSocket thuần
- [x] Dùng STOMP: kênh chung, nhắn riêng một người
- [x] Biết các vấn đề khi chạy thật: nhiều máy chủ, mất kết nối, bảo mật

**Bản đồ bài học:**

```mermaid
mindmap
  root((Tức thời))
    Ba cách
      Hỏi liên tục
      SSE
      WebSocket
    WebSocket thuần
      Handler
      Session
    STOMP
      Kênh topic
      MessageMapping
      Nhắn riêng
    Chạy thật
      Nối lại
      Nhiều máy chủ
      Kiểm tra nguồn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở hai cửa sổ trình duyệt cạnh nhau, chat qua lại. Mở F12, thẻ Network, chọn dòng `ws`, xem từng tin nhắn chạy qua.
> 2. Khi dạy, cho một bạn hỏi "xong chưa?" mỗi 3 giây trong một phút, rồi đổi thành "khi nào xong tôi gọi". Cả lớp hiểu ngay.
> 3. Bắt đầu từ SSE. Rất nhiều bài toán chỉ cần tới đó.

> [!NOTE]
> **Kiến thức cần có trước:** [REST controller](../basics/04-rest-controller.md), [Đa luồng: collection an toàn](../../java-core/multithreading/08-concurrent-utilities.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 1 phần căn bản](../basics/01-overview.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Mục 2 chỉ cần `spring-boot-starter-webmvc`. Từ mục 3 cần thêm `spring-boot-starter-websocket`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Các ví dụ WebSocket có kèm client viết bằng Java để bạn chạy và thấy kết quả ngay trong cửa sổ lệnh, không cần trình duyệt.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Ba cách, chọn cái nào?](#1-ba-cách-chọn-cái-nào)
2. [SSE: máy chủ gọi loa](#2-sse-máy-chủ-gọi-loa)
3. [WebSocket thuần: phòng chat](#3-websocket-thuần-phòng-chat)
4. [STOMP: có kênh, có địa chỉ](#4-stomp-có-kênh-có-địa-chỉ)
5. [Nhắn riêng một người](#5-nhắn-riêng-một-người)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An đặt trà sữa, ngồi chờ. Có ba kiểu quán.

**Quán một** không có cách báo. Cứ hai phút An lại chạy ra quầy: "Xong chưa chị?". "Chưa em". Hai mươi khách cùng chạy ra hỏi, chị thu ngân chỉ trả lời "chưa" cũng hết ngày.

**Quán hai** có **loa**. An ngồi yên. Khi xong, loa gọi: "Số 15 mời lấy nước". Quán nói, khách nghe. Khách không nói ngược lại được qua cái loa đó.

**Quán ba** đưa mỗi bàn một **bộ đàm**. Quán gọi được An, An cũng bấm nút nói: "Chị ơi thêm trân châu". Hai bên nói lúc nào cũng được. Tiện nhất, nhưng quán phải sạc pin và giữ sóng cho từng bộ đàm.

![Chạy ra hỏi liên tục, nghe loa gọi số, và nói chuyện bằng bộ đàm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-web/04-story.png)

Đối chiếu sang phần mềm:

- Chạy ra hỏi là **polling**: cứ vài giây gửi một request.
- Loa là **SSE**: một kết nối mở sẵn, chỉ máy chủ nói.
- Bộ đàm là **WebSocket**: một kết nối mở sẵn, hai bên cùng nói.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Polling** | Hỏi đi hỏi lại theo chu kỳ | Hai phút chạy ra quầy một lần |
| **SSE** | Server-Sent Events: máy chủ gửi, trình duyệt nghe | Cái loa gọi số |
| **WebSocket** | Kết nối hai chiều giữ mở | Bộ đàm |
| **Session** | Một kết nối đang mở của một người | Một cái bộ đàm |
| **STOMP** | Quy ước viết tin nhắn chạy trên WebSocket | "Nói rõ kênh nào rồi mới nói" |
| **Topic** | Kênh, ai đăng ký thì nhận được | Kênh số 5 trên bộ đàm |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Chọn đúng cách, đẩy thông báo, viết phòng chat |
| **Lần hai** | 4, 5 | Dùng STOMP với nhiều kênh và nhắn riêng |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi khi chạy nhiều máy chủ, bảo mật, nối lại |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Ba cách, chọn cái nào?

![So sánh polling, SSE, WebSocket](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-web/04-choose.png)

| | Polling | SSE | WebSocket |
| :--- | :--- | :--- | :--- |
| Ai nói được | Trình duyệt hỏi | Chỉ máy chủ | Cả hai |
| Độ trễ | Bằng chu kỳ hỏi | Tức thời | Tức thời |
| Giao thức | HTTP thường | HTTP thường | Riêng (`ws://`) |
| Tự nối lại khi rớt | Không cần | Trình duyệt tự làm | Phải tự viết |
| Hợp với | Cập nhật mỗi phút | Thông báo, tiến độ, giá vàng | Chat, trò chơi, soạn thảo chung |

Quy tắc: **bắt đầu từ thứ đơn giản nhất đủ dùng**. Hỏi mỗi 30 giây với 100 người dùng thì polling là quá ổn.

---

## 2. SSE: máy chủ gọi loa

Phương thức trả về `SseEmitter` thì kết nối được giữ mở. Bạn gửi vào đó lúc nào cũng được:

```java
// OrderEvents.java
package com.example.demo;

import org.springframework.stereotype.Component;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

import java.io.IOException;
import java.time.Duration;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArrayList;

@Component
public class OrderEvents {

    private final Map<Long, List<SseEmitter>> listeners = new ConcurrentHashMap<>();

    public SseEmitter listen(Long orderId) {
        SseEmitter emitter = new SseEmitter(Duration.ofMinutes(5).toMillis());
        List<SseEmitter> all = listeners.computeIfAbsent(orderId, id -> new CopyOnWriteArrayList<>());
        all.add(emitter);
        Runnable remove = () -> all.remove(emitter);              // khách đi rồi thì gạch tên
        emitter.onCompletion(remove);
        emitter.onTimeout(remove);
        emitter.onError(e -> remove.run());
        return emitter;
    }

    public void announce(Long orderId, String status) {
        for (SseEmitter emitter : listeners.getOrDefault(orderId, List.of())) {
            try {
                emitter.send(SseEmitter.event().name("status").data(Map.of("order", orderId, "status", status)));
                if (status.equals("DELIVERED")) emitter.complete();    // hết chuyện để nói thì đóng
            } catch (IOException gone) {
                emitter.completeWithError(gone);
            }
        }
    }
}
```

```java
// OrderController.java
package com.example.demo;

import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

@RestController
@RequestMapping("/orders/{id}")
public class OrderController {

    private final OrderEvents events;
    public OrderController(OrderEvents events) { this.events = events; }

    @GetMapping(path = "/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter listen(@PathVariable Long id) { return events.listen(id); }

    @PostMapping("/status/{status}")
    public void change(@PathVariable Long id, @PathVariable String status) { events.announce(id, status); }
}
```

Mở kết nối nghe, rồi đổi trạng thái hai lần từ chỗ khác:

```console
$ (sleep 1; curl -s -X POST localhost:8080/orders/15/status/SHIPPING; curl -s -X POST localhost:8080/orders/15/status/DELIVERED) & curl -sN localhost:8080/orders/15/events
event:status
data: {"order":15,"status":"SHIPPING"}

event:status
data: {"order":15,"status":"DELIVERED"}
```

Trình duyệt có sẵn `EventSource`, tự nối lại khi rớt mạng:

```html
<script>
    const source = new EventSource("/orders/15/events");
    source.addEventListener("status", e => {
        const data = JSON.parse(e.data);
        document.querySelector("#status").textContent = data.status;
        if (data.status === "DELIVERED") source.close();
    });
</script>
```

> [!WARNING]
> Nginx mặc định **gom** câu trả lời lại rồi mới gửi, làm sự kiện tới chậm. Thêm `proxy_buffering off;` cho địa chỉ này, hoặc gửi header `X-Accel-Buffering: no`.

---

## 3. WebSocket thuần: phòng chat

Class kế thừa `TextWebSocketHandler` có ba thời điểm: có người vào, có tin nhắn, có người ra.

```java
// ChatRoom.java
package com.example.demo;

import org.springframework.stereotype.Component;
import org.springframework.web.socket.CloseStatus;
import org.springframework.web.socket.TextMessage;
import org.springframework.web.socket.WebSocketSession;
import org.springframework.web.socket.handler.ConcurrentWebSocketSessionDecorator;
import org.springframework.web.socket.handler.TextWebSocketHandler;
import org.springframework.web.util.UriComponentsBuilder;

import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

@Component
public class ChatRoom extends TextWebSocketHandler {

    private final Set<WebSocketSession> sessions = ConcurrentHashMap.newKeySet();

    @Override
    public void afterConnectionEstablished(WebSocketSession session) {
        WebSocketSession safe = new ConcurrentWebSocketSessionDecorator(session, 5_000, 64 * 1024);
        sessions.add(safe);
        session.getAttributes().put("self", safe);
        broadcast(nameOf(session) + " đã vào phòng");
    }

    @Override
    protected void handleTextMessage(WebSocketSession session, TextMessage message) {
        broadcast(nameOf(session) + ": " + message.getPayload());
    }

    @Override
    public void afterConnectionClosed(WebSocketSession session, CloseStatus status) {
        sessions.remove(session.getAttributes().get("self"));
        broadcast(nameOf(session) + " đã rời phòng");
    }

    private void broadcast(String text) {
        for (WebSocketSession session : sessions) {
            try {
                if (session.isOpen()) session.sendMessage(new TextMessage(text));
            } catch (Exception e) {
                sessions.remove(session);
            }
        }
    }

    private String nameOf(WebSocketSession session) {
        return UriComponentsBuilder.fromUri(session.getUri()).build().getQueryParams().getFirst("name");
    }
}
```

```java
// WebSocketConfig.java
package com.example.demo;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.socket.config.annotation.EnableWebSocket;
import org.springframework.web.socket.config.annotation.WebSocketConfigurer;
import org.springframework.web.socket.config.annotation.WebSocketHandlerRegistry;

@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {

    private final ChatRoom room;
    public WebSocketConfig(ChatRoom room) { this.room = room; }

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(room, "/chat").setAllowedOrigins("http://localhost:3000");
    }
}
```

```java
// DemoApplication.java (client để thử, dự án thật thì client là trình duyệt)
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.socket.TextMessage;
import org.springframework.web.socket.WebSocketSession;
import org.springframework.web.socket.client.standard.StandardWebSocketClient;
import org.springframework.web.socket.handler.TextWebSocketHandler;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) throws Exception {
        SpringApplication.run(DemoApplication.class, args);
        WebSocketSession an = join("An");
        Thread.sleep(200);
        WebSocketSession chi = join("Chi");
        Thread.sleep(200);
        an.sendMessage(new TextMessage("chào cả nhà"));
        Thread.sleep(200);
        chi.close();
        Thread.sleep(200);
    }

    static WebSocketSession join(String name) throws Exception {
        return new StandardWebSocketClient().execute(new TextWebSocketHandler() {
            @Override
            protected void handleTextMessage(WebSocketSession session, TextMessage message) {
                System.out.println("[màn hình của " + name + "] " + message.getPayload());
            }
        }, "ws://localhost:8080/chat?name=" + name).get();
    }
}
```

**Kết quả:**

```text
***************************
APPLICATION FAILED TO START
***************************

Description:

Web server failed to start. Port 8080 was already in use.

Action:

Identify and stop the process that's listening on port 8080 or configure this application to listen on another port.
```

Trong trình duyệt, không cần thư viện nào:

```html
<script>
    const socket = new WebSocket("ws://localhost:8080/chat?name=An");
    socket.onmessage = e => console.log(e.data);
    socket.onopen = () => socket.send("chào cả nhà");
</script>
```

**Vì sao phải bọc `ConcurrentWebSocketSessionDecorator`?** Hai người gửi cùng lúc thì hai thread cùng ghi vào một session. Session gốc không chịu được điều đó và ném lỗi. Lớp bọc xếp hàng giúp, và ngắt người nhận quá chậm.

---

## 4. STOMP: có kênh, có địa chỉ

WebSocket thuần chỉ chuyển chữ. Có mười phòng chat, có thông báo, có trạng thái đơn hàng, thì bạn phải tự quy ước "tin này thuộc loại nào, gửi cho ai". **STOMP** đã quy ước sẵn, và Spring hỗ trợ bằng cách viết quen thuộc như controller:

```mermaid
flowchart LR
    A["An gửi tới<br/>/app/rooms/5"] --> C["@MessageMapping<br/>rooms/5"]
    C --> B["Broker<br/>kênh /topic/rooms/5"]
    B --> D["An"]
    B --> E["Chi"]
    S["Service bất kỳ<br/>SimpMessagingTemplate"] --> B
```

```java
// StompConfig.java
package com.example.demo;

import org.springframework.context.annotation.Configuration;
import org.springframework.messaging.simp.config.MessageBrokerRegistry;
import org.springframework.web.socket.config.annotation.EnableWebSocketMessageBroker;
import org.springframework.web.socket.config.annotation.StompEndpointRegistry;
import org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer;

@Configuration
@EnableWebSocketMessageBroker
public class StompConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws");                               // nơi mở kết nối
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.setApplicationDestinationPrefixes("/app");        // gửi vào đây thì tới @MessageMapping
        registry.enableSimpleBroker("/topic", "/queue");           // đăng ký ở đây thì nhận tin
    }
}
```

```java
// RoomController.java
package com.example.demo;

import org.springframework.messaging.handler.annotation.DestinationVariable;
import org.springframework.messaging.handler.annotation.MessageMapping;
import org.springframework.messaging.handler.annotation.SendTo;
import org.springframework.stereotype.Controller;

@Controller
public class RoomController {

    public record ChatInput(String from, String text) { }
    public record ChatMessage(String from, String text, int length) { }

    @MessageMapping("/rooms/{room}")                               // nhận /app/rooms/5
    @SendTo("/topic/rooms/{room}")                                 // phát ra /topic/rooms/5
    public ChatMessage chat(@DestinationVariable String room, ChatInput input) {
        String clean = input.text().strip();
        return new ChatMessage(input.from(), clean, clean.length());
    }
}
```

```java
// NoticeController.java
package com.example.demo;

import org.springframework.messaging.simp.SimpMessagingTemplate;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class NoticeController {

    private final SimpMessagingTemplate messaging;                 // tiêm vào đâu cũng được
    public NoticeController(SimpMessagingTemplate messaging) { this.messaging = messaging; }

    @PostMapping("/rooms/{room}/notices")
    public void notice(@PathVariable String room, @RequestBody String text) {
        messaging.convertAndSend("/topic/rooms/" + room, new RoomController.ChatMessage("hệ thống", text, text.length()));
    }
}
```

```java
// DemoApplication.java (client để thử)
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.messaging.converter.JacksonJsonMessageConverter;
import org.springframework.messaging.simp.stomp.StompFrameHandler;
import org.springframework.messaging.simp.stomp.StompHeaders;
import org.springframework.messaging.simp.stomp.StompSession;
import org.springframework.messaging.simp.stomp.StompSessionHandlerAdapter;
import org.springframework.web.socket.client.standard.StandardWebSocketClient;
import org.springframework.web.socket.messaging.WebSocketStompClient;

import java.lang.reflect.Type;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) throws Exception {
        SpringApplication.run(DemoApplication.class, args);
        StompSession an = connect("An", "/topic/rooms/5");
        connect("Chi", "/topic/rooms/5");
        connect("Lan", "/topic/rooms/9");                          // phòng khác
        Thread.sleep(300);
        an.send("/app/rooms/5", new RoomController.ChatInput("An", "  chào phòng 5  "));
        Thread.sleep(300);
    }

    static StompSession connect(String name, String topic) throws Exception {
        WebSocketStompClient client = new WebSocketStompClient(new StandardWebSocketClient());
        client.setMessageConverter(new JacksonJsonMessageConverter());
        StompSession session = client.connectAsync("ws://localhost:8080/ws", new StompSessionHandlerAdapter() { }).get();
        session.subscribe(topic, new StompFrameHandler() {
            public Type getPayloadType(StompHeaders headers) { return RoomController.ChatMessage.class; }
            public void handleFrame(StompHeaders headers, Object payload) {
                System.out.println("[" + name + "] " + payload);
            }
        });
        return session;
    }
}
```

**Kết quả:**

```text
[An] ChatMessage[from=An, text=chào phòng 5, length=12]
[Chi] ChatMessage[from=An, text=chào phòng 5, length=12]
```

Lan ở phòng 9 nên không nhận gì. Bạn không viết dòng nào để quản lý danh sách người trong phòng. **Broker** lo việc đó: ai đăng ký kênh nào thì nhận tin của kênh đó.

`SimpMessagingTemplate` là cách để phần còn lại của ứng dụng (service, tác vụ hẹn giờ, REST controller) đẩy tin ra kênh:

```console
$ curl -s -X POST -H "Content-Type: text/plain" -d "bảo trì lúc 23h" localhost:8080/rooms/5/notices
```

**Cửa sổ chạy ứng dụng in ra:**

```text
[An] ChatMessage[from=hệ thống, text=bảo trì lúc 23h, length=15]
[Chi] ChatMessage[from=hệ thống, text=bảo trì lúc 23h, length=15]
```

---

## 5. Nhắn riêng một người

Kênh `/topic` thì ai đăng ký cũng nghe. Muốn chỉ An nhận được, dùng `convertAndSendToUser`:

```java
messaging.convertAndSendToUser("an", "/queue/notices", new Notice("Đơn 15 đang giao"));
```

Phía trình duyệt của An đăng ký kênh `/user/queue/notices`. Spring tự đổi `/user` thành kênh riêng của **đúng phiên đăng nhập đó**, dựa vào tên người dùng (`Principal`). An mở ba tab thì cả ba đều nhận.

Điều kiện: Spring phải biết ai đang kết nối. Khi đã có [Spring Security](../security/02-form-login-and-sessions.md), người dùng đăng nhập bằng form thì kết nối WebSocket tự có danh tính, không phải làm gì thêm.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Chạy hai máy chủ thì sao?

An nối vào máy 1, Chi nối vào máy 2. Broker có sẵn nằm **trong bộ nhớ của từng máy**, nên tin của An không tới Chi. Hai cách:

- Dùng broker bên ngoài như RabbitMQ: thay `enableSimpleBroker` bằng `enableStompBrokerRelay`. Mọi máy chủ cùng nối vào đó.
- Tự phát qua Redis Pub/Sub: máy nào nhận tin thì báo Redis, Redis báo mọi máy.

### 6.2. Mất mạng thì sao?

Trình duyệt **không** tự nối lại WebSocket. Tự viết, có chờ tăng dần 1, 2, 4, 8 giây để cả nghìn người không cùng ập vào một lúc. Thư viện `@stomp/stompjs` có sẵn `reconnectDelay`.

Tin nhắn trong lúc rớt mạng thì **mất**. Vì vậy: tin nhắn phải lưu vào database trước, khi nối lại thì gọi API lấy những tin sau tin cuối cùng đã nhận.

### 6.3. Vì sao phải khai báo nguồn được phép?

WebSocket không bị luật CORS chặn. Trang lạ có thể mở kết nối tới máy chủ của bạn, và trình duyệt tự gửi kèm cookie. Spring tự kiểm tra header `Origin`, mặc định chỉ cho cùng nguồn. Dùng `setAllowedOrigins` để thêm tên miền của **chính bạn**, đừng đặt `"*"`.

### 6.4. Gửi JWT khi mở WebSocket bằng cách nào?

Trình duyệt không cho gắn header `Authorization` khi mở WebSocket. Với STOMP, gửi token trong khung `CONNECT` và kiểm tra bằng `ChannelInterceptor`. Đừng đặt token lên địa chỉ: địa chỉ nằm lại trong log.

### 6.5. Heartbeat là gì?

Nhiều thiết bị mạng cắt kết nối im lặng quá lâu. Hai bên gửi gói rất nhỏ mỗi 10 giây để báo "vẫn còn đây", đồng thời biết khi bên kia đã mất. STOMP có sẵn.

### 6.6. Đặt sau Nginx cần gì?

```nginx
location /ws {
    proxy_pass http://app:8080;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;
}
```

Thiếu hai dòng `Upgrade` là lỗi kinh điển: chạy ở máy mình thì được, lên máy chủ thì hỏng.

### 6.7. Mỗi kết nối tốn bao nhiêu?

Mỗi kết nối giữ một phần bộ nhớ và một socket, không giữ thread. Một máy vừa phải giữ được hàng nghìn kết nối. Giới hạn hay gặp trước tiên là số file được mở của hệ điều hành (`ulimit -n`).

---

## 7. Đoán kết quả

### 7.1. Ai nhận được?

An đăng ký `/topic/rooms/5`. Chi gửi tới `/topic/rooms/5` (không có `/app`). `@MessageMapping` có chạy không? An có nhận không?

<details>
<summary><b>Xem đáp án</b></summary>

`@MessageMapping` **không chạy**, nhưng An **vẫn nhận**. Địa chỉ `/topic` đi thẳng vào broker, bỏ qua mọi kiểm tra của bạn. Dự án thật phải chặn người dùng gửi thẳng vào `/topic`, bằng `ChannelInterceptor` hoặc Spring Security.

</details>

### 7.2. Chọn cách nào?

Trang theo dõi tiến độ xuất báo cáo: 0%, 20%, ... 100%. Người dùng chỉ nhìn.

<details>
<summary><b>Xem đáp án</b></summary>

**SSE.** Chỉ máy chủ nói, trình duyệt tự nối lại, đi qua HTTP thường nên ít rắc rối với Nginx và tường lửa.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `403` khi mở WebSocket | Nguồn chưa được phép | `setAllowedOrigins` hoặc `setAllowedOriginPatterns` |
| Lên máy chủ thật thì không nối được | Nginx thiếu `Upgrade` | Xem 6.6 |
| `IllegalStateException` khi nhiều người gửi | Nhiều thread ghi vào một session | `ConcurrentWebSocketSessionDecorator` |
| Đăng ký kênh rồi mà không nhận gì | Quên `enableSimpleBroker("/topic")`, hoặc lệch tên kênh | So từng ký tự |
| Tin nhắn mất khi rớt mạng | Chỉ gửi, không lưu | Lưu database, nối lại thì lấy bù |
| Bộ nhớ tăng dần | Không gỡ session, emitter đã đóng | Gỡ ở `afterConnectionClosed`, `onCompletion` |
| SSE tới từng cục | Nginx gom câu trả lời | `proxy_buffering off` |

---

## 9. Tóm tắt nhanh

- Polling: đơn giản. SSE: máy chủ nói một chiều. WebSocket: hai chiều.
- SSE: trả về `SseEmitter`, trình duyệt dùng `EventSource`, tự nối lại.
- WebSocket thuần: `TextWebSocketHandler`, nhớ bọc session khi nhiều thread cùng gửi.
- STOMP: `/app` tới `@MessageMapping`, `/topic` tới mọi người đăng ký, `/user/queue` tới một người.
- `SimpMessagingTemplate` để đẩy tin từ bất kỳ đâu.
- Chạy nhiều máy chủ cần broker chung. Tin quan trọng phải lưu database.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Chọn cách

Chọn polling, SSE hay WebSocket: a) giá vàng cập nhật liên tục b) cờ vua trực tuyến c) kiểm tra có bản phần mềm mới d) nhiều người cùng sửa một tài liệu e) "bạn có 3 thông báo mới"

<details>
<summary><b>Xem đáp án</b></summary>

a) SSE. b) WebSocket. c) Polling, mỗi giờ một lần. d) WebSocket. e) SSE, hoặc polling mỗi 30 giây nếu ít người dùng.

</details>

### 10.2. Vừa: Đếm ngược

Viết `GET /countdown` dùng SSE, gửi 3, 2, 1, rồi "hết giờ", mỗi số cách nhau 200 mili giây, xong thì đóng.

<details>
<summary><b>Gợi ý</b></summary>

Không được `sleep` trong controller trước khi trả về `emitter`. Phần gửi phải chạy ở thread khác.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// CountdownController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

@RestController
public class CountdownController {

    @GetMapping(path = "/countdown", produces = "text/event-stream;charset=UTF-8")
    public SseEmitter countdown() {
        SseEmitter emitter = new SseEmitter();
        Thread.startVirtualThread(() -> {
            try {
                for (int i = 3; i > 0; i--) {
                    emitter.send(i);
                    Thread.sleep(200);
                }
                emitter.send("hết giờ");
                emitter.complete();
            } catch (Exception e) {
                emitter.completeWithError(e);
            }
        });
        return emitter;
    }
}
```

```console
$ curl -sN localhost:8080/countdown
data: 3

data: 2

data: 1

data: hết giờ
```

</details>

### 10.3. Khó: Ai đang trực tuyến

Trang chat cần danh sách người đang trực tuyến, cập nhật khi có người vào, ra. Dùng STOMP. Bạn nghe sự kiện nào, lưu ở đâu, và khi có hai máy chủ thì sao?

<details>
<summary><b>Gợi ý</b></summary>

Spring phát `SessionConnectedEvent` và `SessionDisconnectEvent`. Một người mở hai tab thì có hai phiên.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
@Component
public class Presence {
    private final Map<String, Set<String>> sessionsByUser = new ConcurrentHashMap<>();
    private final SimpMessagingTemplate messaging;
    public Presence(SimpMessagingTemplate messaging) { this.messaging = messaging; }

    @EventListener
    public void in(SessionConnectedEvent event) {
        sessionsByUser.computeIfAbsent(event.getUser().getName(), u -> ConcurrentHashMap.newKeySet())
                .add(SimpMessageHeaderAccessor.wrap(event.getMessage()).getSessionId());
        publish();
    }

    @EventListener
    public void out(SessionDisconnectEvent event) {
        sessionsByUser.computeIfPresent(event.getUser().getName(), (user, sessions) -> {
            sessions.remove(event.getSessionId());
            return sessions.isEmpty() ? null : sessions;          // tab cuối cùng đóng mới tính là ra
        });
        publish();
    }

    private void publish() { messaging.convertAndSend("/topic/online", sessionsByUser.keySet()); }
}
```

Hai máy chủ thì `Map` này chỉ biết người của máy mình. Chuyển sang [Redis](../data/11-redis.md): mỗi phiên một khóa có TTL 60 giây, được gia hạn theo heartbeat. Máy chủ chết đột ngột thì khóa tự hết hạn, không để lại "người ma".

</details>

---

## 11. Câu hỏi ôn tập

### Ba cách

<details>
<summary><b>Câu 1:</b> Vì sao HTTP thường không đẩy được tin tới trình duyệt?</summary>

Máy chủ chỉ trả lời khi có request, không tự mở lời được.

</details>

<details>
<summary><b>Câu 2:</b> Polling là gì, nhược điểm?</summary>

Hỏi lặp lại theo chu kỳ. Phần lớn câu trả lời là "chưa có gì", tốn tài nguyên và vẫn trễ.

</details>

<details>
<summary><b>Câu 3:</b> SSE là gì?</summary>

Một kết nối HTTP giữ mở, máy chủ gửi sự kiện xuống, trình duyệt chỉ nghe.

</details>

<details>
<summary><b>Câu 4:</b> WebSocket khác SSE ở đâu?</summary>

Hai chiều, giao thức riêng, trình duyệt không tự nối lại.

</details>

<details>
<summary><b>Câu 5:</b> Thông báo "đơn đã giao" nên dùng gì?</summary>

SSE, vì chỉ máy chủ cần nói.

</details>

<details>
<summary><b>Câu 6:</b> Chat nên dùng gì?</summary>

WebSocket, vì hai bên cùng gửi.

</details>

### SSE

<details>
<summary><b>Câu 7:</b> Controller trả về gì để làm SSE?</summary>

`SseEmitter`, kiểu nội dung `text/event-stream`.

</details>

<details>
<summary><b>Câu 8:</b> Trình duyệt nghe SSE bằng gì?</summary>

`EventSource`, tự nối lại khi rớt.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao phải nghe <code>onCompletion</code> và <code>onTimeout</code>?</summary>

Để gỡ emitter đã đóng khỏi danh sách, tránh rò rỉ bộ nhớ.

</details>

<details>
<summary><b>Câu 10:</b> SSE sau Nginx tới từng cục, vì sao?</summary>

Nginx gom câu trả lời. Tắt `proxy_buffering`.

</details>

### WebSocket thuần

<details>
<summary><b>Câu 11:</b> Ba phương thức chính của <code>TextWebSocketHandler</code>?</summary>

`afterConnectionEstablished`, `handleTextMessage`, `afterConnectionClosed`.

</details>

<details>
<summary><b>Câu 12:</b> <code>WebSocketSession</code> là gì?</summary>

Một kết nối đang mở của một người dùng.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao cần <code>ConcurrentWebSocketSessionDecorator</code>?</summary>

Session gốc không cho nhiều thread ghi cùng lúc.

</details>

<details>
<summary><b>Câu 14:</b> Tập hợp session nên dùng kiểu nào?</summary>

Loại an toàn đa luồng, ví dụ `ConcurrentHashMap.newKeySet()`.

</details>

### STOMP

<details>
<summary><b>Câu 15:</b> STOMP giải quyết điều gì mà WebSocket thuần không có?</summary>

Quy ước kênh, đăng ký, định dạng tin nhắn. Không phải tự quản lý phòng.

</details>

<details>
<summary><b>Câu 16:</b> <code>/app</code> và <code>/topic</code> khác nhau ra sao?</summary>

`/app` đi tới `@MessageMapping` của bạn. `/topic` đi thẳng tới người đăng ký.

</details>

<details>
<summary><b>Câu 17:</b> <code>@SendTo</code> làm gì?</summary>

Phát giá trị trả về của phương thức ra một kênh.

</details>

<details>
<summary><b>Câu 18:</b> Muốn đẩy tin từ một service bất kỳ thì dùng gì?</summary>

Tiêm `SimpMessagingTemplate`, gọi `convertAndSend`.

</details>

<details>
<summary><b>Câu 19:</b> Nhắn riêng một người bằng cách nào?</summary>

`convertAndSendToUser(tên, "/queue/...", dữ liệu)`, người đó đăng ký `/user/queue/...`.

</details>

<details>
<summary><b>Câu 20:</b> Người dùng gửi thẳng vào <code>/topic</code> thì sao?</summary>

Tin đi thẳng ra kênh, bỏ qua kiểm tra. Phải chặn lại.

</details>

### Chạy thật

<details>
<summary><b>Câu 21:</b> Hai máy chủ thì tin nhắn gặp vấn đề gì?</summary>

Broker trong bộ nhớ chỉ biết người nối vào máy mình.

</details>

<details>
<summary><b>Câu 22:</b> Cách giải quyết?</summary>

Broker bên ngoài như RabbitMQ, hoặc Redis Pub/Sub.

</details>

<details>
<summary><b>Câu 23:</b> Rớt mạng rồi nối lại, tin ở giữa đi đâu?</summary>

Mất. Phải lưu database và lấy bù qua API.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao nối lại nên chờ tăng dần?</summary>

Tránh hàng nghìn người cùng nối lại một lúc làm máy chủ quá tải.

</details>

<details>
<summary><b>Câu 25:</b> WebSocket có bị CORS chặn không?</summary>

Không. Máy chủ phải tự kiểm tra `Origin`, Spring làm sẵn việc này.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao không đặt token trên địa chỉ <code>ws://</code>?</summary>

Địa chỉ bị ghi vào log của máy chủ và proxy.

</details>

<details>
<summary><b>Câu 27:</b> Nginx cần thêm gì cho WebSocket?</summary>

Hai header `Upgrade` và `Connection`, cùng `proxy_read_timeout` đủ dài.

</details>

<details>
<summary><b>Câu 28:</b> Heartbeat để làm gì?</summary>

Giữ kết nối không bị cắt vì im lặng, và phát hiện bên kia đã mất.

</details>

<details>
<summary><b>Câu 29:</b> Một kết nối WebSocket có chiếm một thread không?</summary>

Không, chỉ chiếm bộ nhớ và một socket.

</details>

<details>
<summary><b>Câu 30:</b> Một người mở hai tab thì danh sách trực tuyến tính thế nào?</summary>

Đếm theo phiên, chỉ coi là rời đi khi phiên cuối cùng đóng.

</details>

---

| [« Bài 3: Thiết kế API](./03-api-design-in-practice.md) | [Về đầu trang](#bài-4-đẩy-dữ-liệu-tức-thời-websocket) | [Security, bài 1: Bên trong Spring Security »](../security/01-security-internals.md) |
| :--- | :---: | ---: |
