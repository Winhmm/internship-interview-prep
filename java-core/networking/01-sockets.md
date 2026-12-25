# Bài 1: Socket, hai chương trình nói chuyện qua mạng (Sockets)

> **Java Core · Lập trình mạng · Bài 1/2**
>
> Tomcat, MySQL, Redis, trò chơi online, ứng dụng chat: bên dưới đều là hai chương trình mở một **đường dây** rồi gửi byte cho nhau. Đường dây đó tên là **socket**. Bài này đi từ một máy chủ chỉ biết "nhại lại", tới phòng chat nhiều người, rồi tự viết một máy chủ web tí hon mà trình duyệt mở được. Xong bài, chữ "HTTP server" không còn bí ẩn nữa.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu IP, cổng, TCP và UDP bằng ví dụ đời thường
- [x] Viết máy chủ và máy khách bằng `ServerSocket` và `Socket`
- [x] Phục vụ nhiều người cùng lúc
- [x] Biết vì sao phải có timeout, và vì sao TCP không giữ ranh giới tin nhắn
- [x] Tự viết một máy chủ HTTP tí hon

**Bản đồ bài học:**

```mermaid
mindmap
  root((Socket))
    Địa chỉ
      IP
      Port
      localhost
    TCP
      ServerSocket
      accept
      InputStream và OutputStream
    Nhiều người
      Mỗi người một luồng
      Luồng ảo
    Bẫy
      Quên flush
      Không timeout
      Ranh giới tin nhắn
    UDP
      DatagramSocket
      Nhanh, có thể mất
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **tổng đài điện thoại của một công ty**. Địa chỉ công ty là IP, số máy lẻ là cổng.
> 2. Khi dạy, chia đôi chương trình: một em chạy máy chủ, một em chạy máy khách, gõ chữ cho nhau trong cùng mạng Wi-Fi. Không gì vui bằng thấy chữ của mình hiện trên máy bạn.
> 3. Ở mục 6, hãy mở trình duyệt vào máy chủ do chính mình viết. Đó là lúc mọi thứ khớp vào nhau.

> [!NOTE]
> **Kiến thức cần có trước:** [Luồng byte](../file-io/02-byte-streams.md), [Reader và Writer](../file-io/03-readers-and-writers.md), [ExecutorService](../multithreading/06-executor-service.md).
>
> **Cách chạy thử code:** mỗi ví dụ lưu thành một file `Main.java` riêng. Mọi ví dụ đã được biên dịch và chạy thật bằng JDK 21. Để bạn chạy được bằng một file, mỗi ví dụ mở cả máy chủ lẫn máy khách trong cùng một chương trình. Cổng `0` nghĩa là "cho tôi một cổng trống bất kỳ".

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Cuộc gọi đầu tiên](#1-cuộc-gọi-đầu-tiên)
2. [Nhiều người cùng lúc](#2-nhiều-người-cùng-lúc)
3. [Timeout: đừng chờ mãi mãi](#3-timeout-đừng-chờ-mãi-mãi)
4. [TCP là dòng nước, không phải những gói hàng](#4-tcp-là-dòng-nước-không-phải-những-gói-hàng)
5. [UDP: gửi bưu thiếp](#5-udp-gửi-bưu-thiếp)
6. [Máy chủ web tí hon](#6-máy-chủ-web-tí-hon)
7. [Ví dụ tổng hợp: phòng chat](#7-ví-dụ-tổng-hợp-phòng-chat)
8. [Những chi tiết hay bị hỏi](#8-những-chi-tiết-hay-bị-hỏi)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Công ty Hoa Mai có **một địa chỉ** và **một tổng đài**. Bên trong có nhiều phòng, mỗi phòng một **số máy lẻ**: bán hàng 80, kế toán 3306, kho 6379.

Cô trực tổng đài ngồi chờ. Chuông reo, cô nhấc máy, rồi **chuyển cuộc gọi cho một nhân viên** nói chuyện riêng với khách. Cô lại ngồi chờ cuộc tiếp theo. Nếu cô tự nói chuyện với từng khách thì người thứ hai phải chờ người thứ nhất nói xong.

Hai bên nối máy rồi thì nói qua nói lại tùy ý, tới khi một bên **gác máy**.

Có hôm một khách gọi tới rồi **im lặng**. Nhân viên cứ cầm máy chờ mãi. Từ đó có luật: ba mươi giây không nói gì thì gác.

Công ty còn một cách khác: **gửi bưu thiếp**. Viết, bỏ thùng thư, xong. Nhanh gọn, khỏi chờ ai nhấc máy. Nhưng thiếp có thể **lạc**, hoặc thiếp gửi sau tới trước. Mời sinh nhật thì được, chuyển tiền thì không.

- Địa chỉ công ty là **IP**. Số máy lẻ là **cổng** (port).
- Cô tổng đài là **`ServerSocket`** với `accept()`.
- Cuộc gọi đã nối là **`Socket`**.
- "Ba mươi giây không nói thì gác" là **timeout**.
- Bưu thiếp là **UDP**. Điện thoại là **TCP**.

![Tổng đài nhận cuộc gọi rồi chuyển cho nhân viên, mỗi khách một người tiếp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/networking/01-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **IP** | Địa chỉ của một máy trên mạng | Địa chỉ công ty |
| **Port** (cổng) | Số từ 0 tới 65535, chỉ chương trình nào trên máy đó | Số máy lẻ |
| **`localhost`**, `127.0.0.1` | Chính máy này | Gọi nội bộ |
| **TCP** | Có kết nối, đúng thứ tự, không mất | Gọi điện thoại |
| **UDP** | Không kết nối, có thể mất, có thể lộn thứ tự | Bưu thiếp |
| **`ServerSocket`** | Chờ người gọi tới | Cô trực tổng đài |
| **`Socket`** | Một đường dây đã nối | Cuộc gọi |
| **Giao thức** (protocol) | Quy ước hai bên nói với nhau thế nào | "Alo", "tạm biệt" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết được máy chủ và máy khách nói chuyện với nhau |
| **Lần hai** | 4, 6, 7 | Hiểu giao thức, tự viết máy chủ HTTP và phòng chat |
| **Khi ôn phỏng vấn** | 5, 8 | Trả lời câu hỏi TCP và UDP, blocking và NIO |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Cuộc gọi đầu tiên

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.ServerSocket;
import java.net.Socket;
import java.nio.charset.StandardCharsets;

public class Main {
    static void serveOne(ServerSocket server) {
        try (Socket s = server.accept();                                         // đứng chờ tới khi có người gọi
             BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream(), StandardCharsets.UTF_8));
             PrintWriter out = new PrintWriter(s.getOutputStream(), true, StandardCharsets.UTF_8)) {
            for (String line; (line = in.readLine()) != null; ) {                // null: bên kia gác máy
                out.println("echo: " + line);
            }
            System.out.println("[server] client hung up");
        } catch (IOException e) {
            System.out.println("[server] " + e);
        }
    }

    public static void main(String[] args) throws Exception {
        try (ServerSocket server = new ServerSocket(0)) {
            Thread t = Thread.startVirtualThread(() -> serveOne(server));

            try (Socket s = new Socket("localhost", server.getLocalPort());      // bấm số
                 BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream(), StandardCharsets.UTF_8));
                 PrintWriter out = new PrintWriter(s.getOutputStream(), true, StandardCharsets.UTF_8)) {
                out.println("xin chào");
                System.out.println("[client] " + in.readLine());
                out.println("tạm biệt");
                System.out.println("[client] " + in.readLine());
            }
            t.join();
        }
    }
}
```

**Kết quả:**

```text
[client] echo: xin chào
[client] echo: tạm biệt
[server] client hung up
```

Từng bước:

1. `new ServerSocket(port)`: chiếm một cổng và bắt đầu nghe.
2. `accept()`: **đứng chờ**. Có người gọi thì trả về một `Socket` riêng cho người đó.
3. `new Socket(host, port)`: máy khách bấm số.
4. Mỗi `Socket` có **hai ống**: `getInputStream()` để nghe, `getOutputStream()` để nói. Từ đây trở đi, mọi thứ giống hệt đọc ghi file.
5. `readLine()` trả về `null` khi bên kia đóng.

![Máy chủ gọi accept đứng chờ, máy khách kết nối, rồi hai ống dữ liệu ngược chiều nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/networking/01-handshake.png)

> [!NOTE]
> Chữ `true` trong `new PrintWriter(..., true, ...)` là **tự flush** mỗi khi `println`. Quên nó, câu "xin chào" nằm lại trong bộ đệm, máy chủ chờ mãi, máy khách cũng chờ mãi. Đây là lỗi số một của người mới viết socket.

---

## 2. Nhiều người cùng lúc

Máy chủ ở mục 1 chỉ tiếp được **một** người. Đưa mỗi cuộc gọi cho một luồng riêng:

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.ServerSocket;
import java.net.Socket;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class Main {
    static void talk(Socket socket) {
        try (Socket s = socket;
             BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream(), StandardCharsets.UTF_8));
             PrintWriter out = new PrintWriter(s.getOutputStream(), true, StandardCharsets.UTF_8)) {
            String name = in.readLine();
            Thread.sleep(200);                                        // giả làm việc nặng
            out.println("hello " + name);
        } catch (IOException | InterruptedException e) {
            System.out.println("[server] " + e.getMessage());
        }
    }

    static void acceptLoop(ServerSocket server, ExecutorService workers) {
        try {
            while (true) {
                Socket s = server.accept();                           // cô tổng đài: nhận xong giao ngay
                workers.submit(() -> talk(s));
            }
        } catch (IOException e) {
            // server đã đóng: hết giờ làm việc
        }
    }

    static String ask(int port, String name) throws IOException {
        try (Socket s = new Socket("localhost", port);
             BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream(), StandardCharsets.UTF_8));
             PrintWriter out = new PrintWriter(s.getOutputStream(), true, StandardCharsets.UTF_8)) {
            out.println(name);
            return in.readLine();
        }
    }

    public static void main(String[] args) throws Exception {
        try (ServerSocket server = new ServerSocket(0); ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
            pool.submit(() -> acceptLoop(server, pool));
            long start = System.nanoTime();
            List<Future<String>> answers = new ArrayList<>();
            for (int i = 1; i <= 50; i++) {
                String name = "user" + i;
                answers.add(pool.submit(() -> ask(server.getLocalPort(), name)));
            }
            int ok = 0;
            for (Future<String> f : answers) {
                ok += f.get().startsWith("hello user") ? 1 : 0;
            }
            long ms = (System.nanoTime() - start) / 1_000_000;
            System.out.println(ok + " answers, faster than one by one (10000 ms): " + (ms < 2_000));
            server.close();
        }
    }
}
```

**Kết quả:**

```text
50 answers, faster than one by one (10000 ms): true
```

Năm mươi khách, mỗi khách cần 200 mili giây. Phục vụ lần lượt mất 10 giây, phục vụ song song chỉ mất hơn 200 mili giây một chút.

"Mỗi khách một luồng" là cách Tomcat làm suốt nhiều năm, với bể khoảng 200 luồng. [Luồng ảo](../multithreading/09-virtual-threads.md) của Java 21 làm cách viết đơn giản này chịu được hàng chục nghìn kết nối.

---

## 3. Timeout: đừng chờ mãi mãi

```java
import java.io.IOException;
import java.net.ConnectException;
import java.net.InetSocketAddress;
import java.net.ServerSocket;
import java.net.Socket;
import java.net.SocketTimeoutException;

public class Main {
    public static void main(String[] args) throws IOException {
        try (ServerSocket silent = new ServerSocket(0); Socket s = new Socket()) {
            s.connect(new InetSocketAddress("localhost", silent.getLocalPort()), 1_000);   // chờ nối tối đa 1 giây
            s.setSoTimeout(300);                                                           // chờ đọc tối đa 0,3 giây
            try {
                s.getInputStream().read();                                                 // bên kia im lặng
            } catch (SocketTimeoutException e) {
                System.out.println("read: " + e.getMessage());
            }
        }

        int freePort;
        try (ServerSocket temp = new ServerSocket(0)) {
            freePort = temp.getLocalPort();
        }
        try (Socket s = new Socket("localhost", freePort)) {                               // không ai nghe ở đây
            System.out.println("connected?");
        } catch (ConnectException e) {
            System.out.println("connect: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
read: Read timed out
connect: Connection refused
```

| Lỗi | Nghĩa là |
| :--- | :--- |
| `Connection refused` | Tới được máy, nhưng **không ai nghe** ở cổng đó. Dịch vụ chưa chạy, hoặc sai cổng |
| `connect timed out` | **Không tới được** máy. Sai IP, hoặc tường lửa chặn |
| `Read timed out` | Nối được rồi, nhưng bên kia trả lời quá chậm |
| `Connection reset` | Bên kia ngắt đột ngột |
| `UnknownHostException` | Không tìm ra IP của tên miền. Gõ sai tên, hoặc hỏng DNS |
| `BindException: Address already in use` | Cổng đã có chương trình khác chiếm |

Mặc định `Socket` chờ đọc **vô hạn**. Trong mọi chương trình thật, luôn đặt cả hai timeout.

---

## 4. TCP là dòng nước, không phải những gói hàng

Gọi `write` ba lần không có nghĩa là bên kia `read` được ba lần. TCP chỉ hứa: **byte tới đủ và đúng thứ tự**. Chúng có thể dính vào nhau hoặc bị cắt đôi.

```java
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.net.ServerSocket;
import java.net.Socket;
import java.nio.charset.StandardCharsets;

public class Main {
    public static void main(String[] args) throws Exception {
        try (ServerSocket server = new ServerSocket(0)) {
            Thread sender = Thread.startVirtualThread(() -> {
                try (Socket s = new Socket("localhost", server.getLocalPort()); OutputStream out = s.getOutputStream()) {
                    for (String msg : new String[]{"ORDER", "PAY", "SHIP"}) {
                        out.write(msg.getBytes(StandardCharsets.UTF_8));       // ba lần gửi
                    }
                } catch (IOException e) {
                    e.printStackTrace();
                }
            });
            try (Socket s = server.accept(); InputStream in = s.getInputStream()) {
                sender.join();
                byte[] buffer = new byte[100];
                int n = in.read(buffer);                                      // một lần nhận
                System.out.println("one read got: " + new String(buffer, 0, n, StandardCharsets.UTF_8));
            }
        }
    }
}
```

**Kết quả:**

```text
one read got: ORDERPAYSHIP
```

![Ba lần gửi, nhưng bên nhận thấy một dòng byte liền nhau, không biết cắt ở đâu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/networking/01-framing.png)

Muốn tách được từng tin, hai bên phải **quy ước ranh giới**:

- **Ký tự kết thúc**: mỗi tin một dòng, đọc bằng `readLine()`. Redis và phần đầu của HTTP dùng cách này.
- **Ghi độ dài trước**: gửi 4 byte độ dài, rồi tới nội dung. Dùng cho dữ liệu nhị phân.

```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.DataInputStream;
import java.io.DataOutputStream;
import java.io.IOException;
import java.nio.charset.StandardCharsets;

public class Main {
    static final int MAX = 1_000_000;

    static void send(DataOutputStream out, String msg) throws IOException {
        byte[] data = msg.getBytes(StandardCharsets.UTF_8);
        out.writeInt(data.length);                                    // nói trước: sắp tới bao nhiêu byte
        out.write(data);
        out.flush();
    }

    static String receive(DataInputStream in) throws IOException {
        int length = in.readInt();
        if (length < 0 || length > MAX) {                             // đừng tin con số của người lạ
            throw new IOException("bad length " + length);
        }
        byte[] data = new byte[length];
        in.readFully(data);                                           // đọc ĐỦ, không phải đọc một lần
        return new String(data, StandardCharsets.UTF_8);
    }

    public static void main(String[] args) throws IOException {
        ByteArrayOutputStream wire = new ByteArrayOutputStream();     // giả làm đường dây
        DataOutputStream out = new DataOutputStream(wire);
        send(out, "ORDER phở\ncó xuống dòng");
        send(out, "PAY");
        DataInputStream in = new DataInputStream(new ByteArrayInputStream(wire.toByteArray()));
        System.out.println(receive(in).replace("\n", "\\n") + " | " + receive(in));
    }
}
```

**Kết quả:**

```text
ORDER phở\ncó xuống dòng | PAY
```

Kiểm tra `length` là chuyện bảo mật: kẻ xấu gửi con số hai tỉ, máy chủ tạo mảng hai tỉ byte là sập.

---

## 5. UDP: gửi bưu thiếp

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```java
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.net.SocketTimeoutException;
import java.nio.charset.StandardCharsets;

public class Main {
    public static void main(String[] args) throws Exception {
        try (DatagramSocket receiver = new DatagramSocket(0); DatagramSocket sender = new DatagramSocket()) {
            byte[] data = "score 3-1".getBytes(StandardCharsets.UTF_8);
            sender.send(new DatagramPacket(data, data.length, InetAddress.getLoopbackAddress(), receiver.getLocalPort()));

            DatagramPacket packet = new DatagramPacket(new byte[1024], 1024);
            receiver.setSoTimeout(1_000);
            receiver.receive(packet);                                     // mỗi lần nhận đúng một gói
            System.out.println(new String(packet.getData(), 0, packet.getLength(), StandardCharsets.UTF_8));

            sender.send(new DatagramPacket(data, data.length, InetAddress.getLoopbackAddress(), 9));    // không ai nghe
            System.out.println("sent to nobody, no error");
            receiver.setSoTimeout(200);
            try {
                receiver.receive(packet);
            } catch (SocketTimeoutException e) {
                System.out.println("nothing arrived");
            }
        }
    }
}
```

**Kết quả:**

```text
score 3-1
sent to nobody, no error
nothing arrived
```

| | TCP | UDP |
| :--- | :--- | :--- |
| Phải nối trước | Có | Không |
| Bảo đảm tới nơi, đúng thứ tự | Có | Không |
| Giữ ranh giới từng tin | Không | Có |
| Tốc độ | Chậm hơn chút | Nhanh, ít phụ phí |
| Dùng cho | Web, database, email, file | Gọi video, game, DNS, HTTP/3 (QUIC tự lo phần bảo đảm) |

---

## 6. Máy chủ web tí hon

HTTP chỉ là **chữ** đi trên TCP, theo một mẫu quy định. Bạn đã có đủ kiến thức để viết một cái.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStream;
import java.net.ServerSocket;
import java.net.Socket;
import java.nio.charset.StandardCharsets;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.function.Supplier;

class TinyHttpServer implements AutoCloseable {
    private final ServerSocket server;
    private final Map<String, Supplier<String>> routes = new LinkedHashMap<>();
    private final ExecutorService workers = Executors.newVirtualThreadPerTaskExecutor();

    TinyHttpServer(int port) throws IOException {
        server = new ServerSocket(port);
    }

    TinyHttpServer get(String path, Supplier<String> handler) {
        routes.put("GET " + path, handler);
        return this;
    }

    void start() {
        workers.submit(() -> {
            while (!server.isClosed()) {
                Socket s = server.accept();
                workers.submit(() -> handle(s));
            }
            return null;
        });
    }

    private void handle(Socket socket) {
        try (Socket s = socket;
             BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream(), StandardCharsets.UTF_8));
             OutputStream out = s.getOutputStream()) {
            s.setSoTimeout(5_000);
            String requestLine = in.readLine();                           // "GET /hello HTTP/1.1"
            if (requestLine == null) {
                return;
            }
            for (String h; (h = in.readLine()) != null && !h.isEmpty(); ) { }     // bỏ qua header, tới dòng trống
            String[] p = requestLine.split(" ");
            Supplier<String> handler = p.length < 2 ? null : routes.get(p[0] + " " + p[1]);
            respond(out, handler == null ? "404 Not Found" : "200 OK", handler == null ? "không có trang này" : handler.get());
        } catch (IOException e) {
            System.out.println("[server] " + e.getMessage());
        }
    }

    private static void respond(OutputStream out, String status, String body) throws IOException {
        byte[] data = body.getBytes(StandardCharsets.UTF_8);
        String head = "HTTP/1.1 " + status + "\r\n"
                + "Content-Type: text/html; charset=utf-8\r\n"
                + "Content-Length: " + data.length + "\r\n"              // đếm BYTE, không đếm ký tự
                + "Connection: close\r\n\r\n";                           // dòng trống: hết phần đầu
        out.write(head.getBytes(StandardCharsets.US_ASCII));
        out.write(data);
        out.flush();
    }

    int port() {
        return server.getLocalPort();
    }

    @Override
    public void close() throws IOException {
        server.close();
        workers.shutdownNow();
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        try (TinyHttpServer app = new TinyHttpServer(0)
                .get("/", () -> "<h1>Quán của Winhmm</h1>")
                .get("/menu", () -> "<ul><li>Phở</li><li>Trà</li></ul>")) {
            app.start();
            for (String path : new String[]{"/", "/menu", "/admin"}) {
                try (Socket s = new Socket("localhost", app.port())) {    // máy khách cũng viết tay
                    s.getOutputStream().write(("GET " + path + " HTTP/1.1\r\nHost: localhost\r\n\r\n").getBytes(StandardCharsets.US_ASCII));
                    String[] parts = new String(s.getInputStream().readAllBytes(), StandardCharsets.UTF_8).split("\r\n\r\n", 2);
                    System.out.println(path + " -> " + parts[0].lines().findFirst().orElse("") + " | " + parts[1]);
                }
            }
        }
    }
}
```

**Kết quả:**

```text
/ -> HTTP/1.1 200 OK | <h1>Quán của Winhmm</h1>
/menu -> HTTP/1.1 200 OK | <ul><li>Phở</li><li>Trà</li></ul>
/admin -> HTTP/1.1 404 Not Found | không có trang này
```

![Yêu cầu HTTP là vài dòng chữ, dòng trống, rồi tới phần thân](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/networking/01-http.png)

Muốn xem bằng trình duyệt: đổi cổng `0` thành `8080`, bỏ vòng lặp thử, cho `main` ngủ (`Thread.sleep(Long.MAX_VALUE)`), rồi mở `http://localhost:8080/menu`.

Tomcat làm đúng việc này, cộng thêm hơn hai mươi năm xử lý trường hợp khó: giữ kết nối, HTTPS, HTTP/2, dữ liệu tải lên, chống tấn công. Bài sau dùng công cụ có sẵn thay vì tự viết.

---

## 7. Ví dụ tổng hợp: phòng chat

Mỗi người gửi một dòng, mọi người khác đều nhận được. Ghép socket, luồng và một tập hợp an toàn nhiều luồng.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.ServerSocket;
import java.net.Socket;
import java.nio.charset.StandardCharsets;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

class ChatServer implements AutoCloseable {
    private final ServerSocket server = new ServerSocket(0);
    private final Map<String, PrintWriter> people = new ConcurrentHashMap<>();
    private final ExecutorService workers = Executors.newVirtualThreadPerTaskExecutor();

    ChatServer() throws IOException {
        workers.submit(() -> {
            while (true) {
                Socket s = server.accept();
                workers.submit(() -> serve(s));
            }
        });
    }

    private void serve(Socket socket) {
        String name = null;
        try (Socket s = socket;
             BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream(), StandardCharsets.UTF_8));
             PrintWriter out = new PrintWriter(s.getOutputStream(), true, StandardCharsets.UTF_8)) {
            String wanted = in.readLine();                                // dòng đầu: tên
            if (wanted == null || people.putIfAbsent(wanted, out) != null) {
                out.println("! tên đã có người dùng");
                return;
            }
            name = wanted;
            out.println("* chào " + name + ", đang có " + people.size() + " người");
            broadcast(name, "* " + name + " vào phòng");
            for (String line; (line = in.readLine()) != null; ) {
                broadcast(name, name + ": " + line);
            }
        } catch (IOException e) {
            // rớt mạng: coi như đã rời phòng
        } finally {
            if (name != null) {
                people.remove(name);                                      // luôn dọn, dù rời đi kiểu nào
                broadcast(name, "* " + name + " rời phòng");
            }
        }
    }

    private void broadcast(String from, String message) {
        people.forEach((name, out) -> {
            if (!name.equals(from)) {
                out.println(message);
            }
        });
    }

    int port() {
        return server.getLocalPort();
    }

    @Override
    public void close() throws IOException {
        server.close();
        workers.shutdownNow();
    }
}

class ChatClient implements AutoCloseable {
    private final Socket socket;
    private final BufferedReader in;
    private final PrintWriter out;

    ChatClient(int port, String name) throws IOException {
        socket = new Socket("localhost", port);
        socket.setSoTimeout(2_000);
        in = new BufferedReader(new InputStreamReader(socket.getInputStream(), StandardCharsets.UTF_8));
        out = new PrintWriter(socket.getOutputStream(), true, StandardCharsets.UTF_8);
        out.println(name);
    }

    void say(String text) {
        out.println(text);
    }

    String hear() throws IOException {
        return in.readLine();
    }

    @Override
    public void close() throws IOException {
        socket.close();
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        try (ChatServer server = new ChatServer(); ChatClient an = new ChatClient(server.port(), "An")) {
            System.out.println("An hears:   " + an.hear());
            try (ChatClient binh = new ChatClient(server.port(), "Bình")) {
                System.out.println("Bình hears: " + binh.hear());
                System.out.println("An hears:   " + an.hear());
                binh.say("đi ăn phở không?");
                System.out.println("An hears:   " + an.hear());
                an.say("đi!");
                System.out.println("Bình hears: " + binh.hear());
                try (ChatClient fake = new ChatClient(server.port(), "An")) {
                    System.out.println("fake hears: " + fake.hear());
                }
            }
            System.out.println("An hears:   " + an.hear());
        }
    }
}
```

**Kết quả:**

```text
An hears:   * chào An, đang có 1 người
Bình hears: * chào Bình, đang có 2 người
An hears:   * Bình vào phòng
An hears:   Bình: đi ăn phở không?
Bình hears: * An vào phòng
fake hears: ! tên đã có người dùng
An hears:   * Bình rời phòng
```

Hai chỗ đáng học: `putIfAbsent` vừa kiểm tra trùng tên vừa giữ chỗ trong **một bước**, và `finally` bảo đảm người rớt mạng cũng được xóa khỏi danh sách. Thiếu nó, danh sách chỉ có dài thêm, một kiểu [rò rỉ bộ nhớ](../jvm/05-memory-leaks.md).

---

## 8. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Blocking I/O và NIO khác nhau thế nào?

Với `Socket`, luồng gọi `read()` **đứng yên** chờ dữ liệu. **NIO** (`Selector`, `SocketChannel`) cho một luồng trông nhiều kết nối, chỉ xử lý cái nào đang có dữ liệu. Hiệu quả nhưng code rất khó viết, nên người ta dùng thư viện **Netty**. Từ khi có luồng ảo, cách viết đơn giản "mỗi kết nối một luồng" lại cạnh tranh được trong phần lớn trường hợp.

### 8.2. Cổng nào dùng được?

0 tới 1023 dành cho dịch vụ chuẩn (80 HTTP, 443 HTTPS, 22 SSH), trên Linux cần quyền đặc biệt. Ứng dụng của bạn dùng từ 1024 trở lên. Vài cổng quen: 3306 MySQL, 5432 PostgreSQL, 6379 Redis, 8080 Tomcat.

### 8.3. localhost và 0.0.0.0 khác nhau thế nào?

Nghe ở `127.0.0.1` thì chỉ chương trình trên cùng máy gọi được. Nghe ở `0.0.0.0` là nhận từ mọi card mạng. Ứng dụng trong Docker mà chỉ nghe `127.0.0.1` thì bên ngoài container không vào được, dù đã `-p 8080:8080`.

### 8.4. Bắt tay ba bước là gì?

Trước khi gửi dữ liệu, hai bên trao đổi ba gói: SYN, SYN-ACK, ACK. Vì vậy mở kết nối mới luôn tốn ít nhất một lượt đi về, và người ta dùng lại kết nối (keep-alive, [connection pool](../jdbc/03-transactions-and-connection-pool.md)).

### 8.5. WebSocket có phải là Socket không?

Khác. WebSocket là một giao thức chạy trên TCP, bắt đầu bằng một yêu cầu HTTP rồi "nâng cấp" thành đường dây hai chiều. Trình duyệt không mở được socket TCP trần, nên chat trên web dùng WebSocket.

---

## 9. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 9.1. Hai máy chủ một cổng

```java
import java.io.IOException;
import java.net.BindException;
import java.net.ServerSocket;

public class Main {
    public static void main(String[] args) throws IOException {
        try (ServerSocket a = new ServerSocket(0)) {
            try (ServerSocket b = new ServerSocket(a.getLocalPort())) {
                System.out.println("both running");
            } catch (BindException e) {
                System.out.println("BindException: " + e.getMessage());
            }
        }
    }
}
```

**Kết quả:**

```text
BindException: Address already in use
```

Chạy Spring Boot hai lần cũng gặp đúng lỗi này: *"Port 8080 was already in use"*.

### 9.2. Bên kia đã gác máy

```java
import java.net.ServerSocket;
import java.net.Socket;

public class Main {
    public static void main(String[] args) throws Exception {
        try (ServerSocket server = new ServerSocket(0); Socket client = new Socket("localhost", server.getLocalPort())) {
            server.accept().close();
            System.out.println(client.getInputStream().read() + " " + client.isConnected() + " " + client.isClosed());
        }
    }
}
```

**Kết quả:**

```text
-1 true false
```

`read()` trả về `-1`: bên kia đã đóng. Nhưng `isConnected()` vẫn là `true` (nghĩa là "đã từng nối được"), và `isClosed()` chỉ nói về phía **mình**. Cách duy nhất để biết bên kia còn đó hay không là đọc hoặc ghi thử.

### 9.3. Kết nối trước khi accept

```java
import java.net.ServerSocket;
import java.net.Socket;

public class Main {
    public static void main(String[] args) throws Exception {
        try (ServerSocket server = new ServerSocket(0); Socket client = new Socket("localhost", server.getLocalPort())) {
            client.getOutputStream().write('A');
            System.out.println("client already sent");
            try (Socket s = server.accept()) {
                System.out.println((char) s.getInputStream().read());
            }
        }
    }
}
```

**Kết quả:**

```text
client already sent
A
```

Hệ điều hành nhận cuộc gọi và xếp hàng chờ (**backlog**), trước cả khi chương trình gọi `accept()`.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Quên `flush` | Hai bên chờ nhau mãi. `PrintWriter` với tự flush |
| 2 | Không đặt timeout | Một khách im lặng giữ luồng vô thời hạn |
| 3 | Xử lý khách ngay trong vòng lặp `accept` | Người sau phải chờ người trước |
| 4 | Tin rằng một `read` là một tin nhắn | Tin bị dính hoặc cắt đôi. Phải có ranh giới |
| 5 | Dùng `readLine` khi bên kia không gửi xuống dòng | Chờ mãi |
| 6 | Tạo mảng theo độ dài do bên kia gửi mà không giới hạn | Bị đánh sập vì hết bộ nhớ |
| 7 | Không chỉ rõ bảng mã | Tiếng Việt hỏng khi hai máy khác cấu hình |
| 8 | Quên xóa người đã rời khỏi danh sách | Rò rỉ, gửi vào đường dây chết |
| 9 | Tự viết máy chủ HTTP cho dự án thật | Dùng Tomcat, Jetty, Netty |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **IP** chỉ máy, **cổng** chỉ chương trình.
> - Máy chủ: `ServerSocket`, `accept()`. Máy khách: `new Socket(host, port)`.
> - Có `Socket` rồi thì đọc ghi như file. Nhớ **flush** và **UTF-8**.
> - Mỗi khách một luồng, tốt nhất là luồng ảo.
> - Luôn đặt **timeout** cho nối và cho đọc.
> - TCP là **dòng byte**: tự quy ước ranh giới tin nhắn.
> - UDP nhanh nhưng có thể mất gói.
> - HTTP là chữ theo mẫu, đi trên TCP.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Dò cổng

Viết `isOpen(host, port)` trả về `true` nếu có chương trình đang nghe ở cổng đó, chờ tối đa 300 mili giây.

**Kết quả cần in ra** cho một cổng đang mở và chính cổng đó sau khi đóng:

```text
true false
```

<details>
<summary><b>Gợi ý</b></summary>

`new Socket()` rồi `connect(new InetSocketAddress(host, port), 300)`. Nối được là mở.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.IOException;
import java.net.InetSocketAddress;
import java.net.ServerSocket;
import java.net.Socket;

public class Main {
    static boolean isOpen(String host, int port) {
        try (Socket s = new Socket()) {
            s.connect(new InetSocketAddress(host, port), 300);
            return true;
        } catch (IOException e) {
            return false;
        }
    }

    public static void main(String[] args) throws IOException {
        ServerSocket server = new ServerSocket(0);
        int port = server.getLocalPort();
        System.out.print(isOpen("localhost", port) + " ");
        server.close();
        System.out.println(isOpen("localhost", port));
    }
}
```

Dùng để chờ MySQL sẵn sàng trước khi chạy ứng dụng. Chỉ dò máy của mình hoặc máy bạn được phép.

</details>

### 12.2. Vừa: Máy tính qua mạng

Máy chủ nhận mỗi dòng dạng `12 + 30`, trả về kết quả hoặc `ERROR: ...`. Gõ `quit` thì máy chủ đóng cuộc gọi. Lỗi của một dòng không được làm sập cuộc gọi.

**Kết quả cần in ra:**

```text
12 + 30 -> 42
7 / 0 -> ERROR: / by zero
2 ^ 3 -> ERROR: unknown operator ^
hello -> ERROR: expected: number operator number
6 * 7 -> 42
quit -> null
```

<details>
<summary><b>Gợi ý</b></summary>

Tách phần tính toán `String evaluate(String line)` ra riêng, để viết và thử không cần mạng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.ServerSocket;
import java.net.Socket;
import java.nio.charset.StandardCharsets;

public class Main {
    static String evaluate(String line) {
        String[] p = line.split(" ");
        try {
            long a = Long.parseLong(p[0]), b = Long.parseLong(p[2]);
            return String.valueOf(switch (p[1]) {
                case "+" -> a + b;
                case "-" -> a - b;
                case "*" -> a * b;
                case "/" -> a / b;
                default -> throw new IllegalArgumentException("unknown operator " + p[1]);
            });
        } catch (NumberFormatException | ArrayIndexOutOfBoundsException e) {
            return "ERROR: expected: number operator number";
        } catch (IllegalArgumentException | ArithmeticException e) {
            return "ERROR: " + e.getMessage();
        }
    }

    static void serve(ServerSocket server) {
        try (Socket s = server.accept();
             BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream(), StandardCharsets.UTF_8));
             PrintWriter out = new PrintWriter(s.getOutputStream(), true, StandardCharsets.UTF_8)) {
            for (String line; (line = in.readLine()) != null && !line.equals("quit"); ) {
                out.println(evaluate(line));
            }
        } catch (IOException e) {
            System.out.println(e.getMessage());
        }
    }

    public static void main(String[] args) throws Exception {
        try (ServerSocket server = new ServerSocket(0)) {
            Thread.startVirtualThread(() -> serve(server));
            try (Socket s = new Socket("localhost", server.getLocalPort());
                 BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream(), StandardCharsets.UTF_8));
                 PrintWriter out = new PrintWriter(s.getOutputStream(), true, StandardCharsets.UTF_8)) {
                for (String q : new String[]{"12 + 30", "7 / 0", "2 ^ 3", "hello", "6 * 7", "quit"}) {
                    out.println(q);
                    System.out.println(q + " -> " + in.readLine());
                }
            }
        }
    }
}
```

`NumberFormatException` là con của `IllegalArgumentException`, nên phải bắt nó **trước**.

</details>

### 12.3. Khó: Máy chủ giữ khóa và giá trị

Viết một Redis tí hon: nhận lệnh `SET key value`, `GET key`, `DEL key`, `INCR key`. Nhiều máy khách cùng lúc `INCR` thì không được mất lần nào.

**Kết quả cần in ra** khi 10 máy khách, mỗi máy gọi `INCR visits` 100 lần:

```text
[OK, Nguyễn Văn An, ERR not a number, 1, (nil), ERR syntax]
visits = [1000]
```

<details>
<summary><b>Gợi ý</b></summary>

`ConcurrentHashMap.merge` tăng giá trị trong một bước nguyên tử. Lệnh `SET` có thể chứa dấu cách trong giá trị: dùng `split(" ", 3)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.ServerSocket;
import java.net.Socket;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class Main {
    static final Map<String, String> DATA = new ConcurrentHashMap<>();

    static String run(String line) {
        String[] p = line.split(" ", 3);
        if (p.length < 2) {
            return "ERR syntax";
        }
        try {
            return switch (p[0]) {
                case "SET" -> {
                    if (p.length < 3) {
                        yield "ERR syntax";
                    }
                    DATA.put(p[1], p[2]);
                    yield "OK";
                }
                case "GET" -> DATA.getOrDefault(p[1], "(nil)");
                case "DEL" -> DATA.remove(p[1]) == null ? "0" : "1";
                case "INCR" -> DATA.merge(p[1], "1", (old, one) -> String.valueOf(Long.parseLong(old) + 1));
                default -> "ERR unknown command";
            };
        } catch (NumberFormatException e) {
            return "ERR not a number";
        }
    }

    static void talk(Socket socket) {
        try (Socket s = socket;
             BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream(), StandardCharsets.UTF_8));
             PrintWriter out = new PrintWriter(s.getOutputStream(), true, StandardCharsets.UTF_8)) {
            for (String line; (line = in.readLine()) != null; ) {
                out.println(run(line));
            }
        } catch (IOException e) {
            // máy khách rời đi
        }
    }

    static List<String> send(int port, List<String> commands) throws IOException {
        try (Socket s = new Socket("localhost", port);
             BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream(), StandardCharsets.UTF_8));
             PrintWriter out = new PrintWriter(s.getOutputStream(), true, StandardCharsets.UTF_8)) {
            List<String> answers = new ArrayList<>();
            for (String c : commands) {
                out.println(c);
                answers.add(in.readLine());
            }
            return answers;
        }
    }

    public static void main(String[] args) throws Exception {
        try (ServerSocket server = new ServerSocket(0)) {
            Thread.startVirtualThread(() -> {
                try {
                    while (true) {
                        Socket s = server.accept();
                        Thread.startVirtualThread(() -> talk(s));
                    }
                } catch (IOException e) {
                    // đóng cửa
                }
            });
            int port = server.getLocalPort();
            System.out.println(send(port, List.of("SET name Nguyễn Văn An", "GET name", "INCR name", "DEL name", "GET name", "PING")));
            List<Thread> clients = new ArrayList<>();
            for (int i = 0; i < 10; i++) {
                clients.add(Thread.startVirtualThread(() -> {
                    try {
                        send(port, java.util.Collections.nCopies(100, "INCR visits"));
                    } catch (IOException e) {
                        e.printStackTrace();
                    }
                }));
            }
            for (Thread t : clients) {
                t.join();
            }
            System.out.println("visits = " + send(port, List.of("GET visits")));
        }
    }
}
```

Redis thật chạy mọi lệnh trên **một luồng**, nên `INCR` của nó tự nhiên không bao giờ bị mất. Ở đây ta có nhiều luồng nên phải nhờ `merge`.

</details>

---

## 13. Câu hỏi ôn tập

### Địa chỉ

<details>
<summary><b>Câu 1:</b> IP và cổng khác nhau thế nào?</summary>

IP chỉ ra máy nào trên mạng. Cổng chỉ ra chương trình nào trên máy đó.

</details>

<details>
<summary><b>Câu 2:</b> <code>localhost</code> là gì?</summary>

Chính máy đang chạy chương trình, thường là `127.0.0.1`.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao ứng dụng trong container phải nghe ở <code>0.0.0.0</code>?</summary>

Nghe ở `127.0.0.1` thì chỉ bên trong container gọi được, bên ngoài không vào được dù đã mở cổng.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao web thường ở cổng 8080 lúc phát triển?</summary>

Cổng dưới 1024 cần quyền đặc biệt trên Linux, và 80 thường đã có chương trình khác dùng.

</details>

### Socket

<details>
<summary><b>Câu 5:</b> <code>ServerSocket</code> và <code>Socket</code> khác nhau thế nào?</summary>

`ServerSocket` chỉ ngồi chờ người gọi tới. `Socket` là đường dây đã nối với một người cụ thể.

</details>

<details>
<summary><b>Câu 6:</b> <code>accept()</code> làm gì?</summary>

Đứng chờ tới khi có kết nối, rồi trả về một `Socket` riêng cho kết nối đó.

</details>

<details>
<summary><b>Câu 7:</b> Đọc ghi trên <code>Socket</code> bằng gì?</summary>

`getInputStream()` và `getOutputStream()`, giống hệt đọc ghi file.

</details>

<details>
<summary><b>Câu 8:</b> <code>readLine()</code> trả về <code>null</code> khi nào?</summary>

Khi bên kia đã đóng đường dây.

</details>

<details>
<summary><b>Câu 9:</b> Quên <code>flush</code> thì chuyện gì xảy ra?</summary>

Dữ liệu nằm lại trong bộ đệm, bên kia không nhận được, cả hai chờ nhau mãi.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao phải chỉ rõ UTF-8 khi tạo <code>Reader</code> và <code>Writer</code>?</summary>

Hai máy có thể có bảng mã mặc định khác nhau, tiếng Việt sẽ hỏng.

</details>

### Nhiều người

<details>
<summary><b>Câu 11:</b> Vì sao máy chủ phải giao mỗi kết nối cho một luồng khác?</summary>

Để luồng chính quay lại `accept` ngay. Không thì người thứ hai phải chờ người thứ nhất xong.

</details>

<details>
<summary><b>Câu 12:</b> Luồng ảo giúp gì cho máy chủ kiểu này?</summary>

Mỗi kết nối một luồng mà vẫn rất nhẹ, chịu được hàng chục nghìn kết nối đang chờ.

</details>

<details>
<summary><b>Câu 13:</b> NIO khác cách dùng <code>Socket</code> thông thường thế nào?</summary>

Một luồng trông nhiều kết nối nhờ `Selector`, chỉ xử lý cái đang có dữ liệu, thay vì mỗi kết nối giữ một luồng đứng chờ.

</details>

<details>
<summary><b>Câu 14:</b> Netty là gì?</summary>

Thư viện mạng hiệu năng cao dựa trên NIO, là nền của nhiều framework như Spring WebFlux và gRPC.

</details>

### Timeout và lỗi

<details>
<summary><b>Câu 15:</b> Hai loại timeout cần đặt?</summary>

Timeout khi nối (`connect(address, ms)`) và timeout khi đọc (`setSoTimeout(ms)`).

</details>

<details>
<summary><b>Câu 16:</b> <code>Connection refused</code> nghĩa là gì?</summary>

Tới được máy nhưng không có chương trình nào nghe ở cổng đó.

</details>

<details>
<summary><b>Câu 17:</b> <code>connect timed out</code> thường do đâu?</summary>

Không tới được máy: sai IP, máy tắt, hoặc tường lửa chặn.

</details>

<details>
<summary><b>Câu 18:</b> <code>Address already in use</code> xử lý thế nào?</summary>

Tìm và tắt chương trình đang chiếm cổng, hoặc đổi sang cổng khác.

</details>

<details>
<summary><b>Câu 19:</b> <code>socket.isConnected()</code> có cho biết bên kia còn đó không?</summary>

Không. Nó chỉ cho biết đã từng nối được. Phải đọc hoặc ghi thử.

</details>

### TCP và UDP

<details>
<summary><b>Câu 20:</b> TCP bảo đảm điều gì?</summary>

Byte tới đủ, đúng thứ tự, không trùng, hoặc báo lỗi.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao gửi ba lần mà bên kia nhận một lần?</summary>

TCP là dòng byte liên tục, không giữ ranh giới từng lần gửi.

</details>

<details>
<summary><b>Câu 22:</b> Hai cách tạo ranh giới tin nhắn?</summary>

Dùng ký tự kết thúc như xuống dòng, hoặc gửi độ dài trước nội dung.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao phải kiểm tra độ dài do bên kia gửi?</summary>

Kẻ xấu gửi con số rất lớn làm máy chủ tạo mảng khổng lồ rồi hết bộ nhớ.

</details>

<details>
<summary><b>Câu 24:</b> UDP hợp với việc gì?</summary>

Gọi video, game, DNS: cần nhanh, mất vài gói không sao.

</details>

<details>
<summary><b>Câu 25:</b> Bắt tay ba bước là gì?</summary>

SYN, SYN-ACK, ACK: ba gói trao đổi để mở kết nối TCP trước khi gửi dữ liệu.

</details>

### HTTP

<details>
<summary><b>Câu 26:</b> HTTP liên quan gì tới TCP?</summary>

HTTP/1.1 là văn bản theo mẫu quy định, gửi trên một kết nối TCP.

</details>

<details>
<summary><b>Câu 27:</b> Một phản hồi HTTP gồm những phần nào?</summary>

Dòng trạng thái, các header, một dòng trống, rồi tới phần thân.

</details>

<details>
<summary><b>Câu 28:</b> <code>Content-Length</code> đếm ký tự hay byte?</summary>

Byte. Chữ tiếng Việt có dấu chiếm nhiều byte, đếm ký tự sẽ bị cắt mất phần cuối.

</details>

<details>
<summary><b>Câu 29:</b> WebSocket khác socket TCP thế nào?</summary>

WebSocket là giao thức chạy trên TCP, khởi đầu bằng yêu cầu HTTP, dùng được từ trình duyệt.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao người ta dùng lại kết nối thay vì mở mới mỗi lần?</summary>

Mở mới tốn lượt bắt tay TCP và TLS. Keep-alive và connection pool tránh được chi phí đó.

</details>

---

| [« Phần JDBC: Transaction và Connection pool](../jdbc/03-transactions-and-connection-pool.md) | [Về đầu trang](#bài-1-socket-hai-chương-trình-nói-chuyện-qua-mạng-sockets) | [Bài 2: HTTP Client »](./02-http-client.md) |
| :--- | :---: | ---: |
