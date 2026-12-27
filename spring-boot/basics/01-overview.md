# Bài 1: Bức tranh toàn cảnh (Spring Boot Overview)

> **Spring Boot · Căn bản · Bài 1/20**
>
> Hai mươi bài này đi cùng nhau thành **một khóa vừa học vừa làm**. Học xong, bạn có trong tay một website bán hàng chạy thật: có sản phẩm, giỏ hàng, đặt hàng, đăng nhập, trang quản lý, dữ liệu nằm trong MySQL. Quan trọng hơn, ở mỗi bước bạn biết **Spring đang làm gì phía sau**, chứ không chỉ chép code cho chạy. Bài đầu tiên chưa cần cài gì. Nó trả lời ba câu hỏi: web hoạt động thế nào, Spring sinh ra để làm gì, và chúng ta sắp xây cái gì.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể lại được đường đi của một cú bấm chuột, từ trình duyệt tới database rồi quay về
- [x] Hiểu vì sao viết web bằng Java thuần thì được, nhưng rất cực
- [x] Nói được Spring là gì, Spring Boot thêm gì vào Spring
- [x] Phân biệt framework với thư viện
- [x] Hình dung rõ project bán hàng sẽ xây, và mỗi bài thêm được phần nào

**Bản đồ bài học:**

```mermaid
mindmap
  root((Toàn cảnh))
    Web hoạt động
      Client và server
      Request và response
      Database
    Java thuần
      Làm được
      Nhưng cực
    Spring
      Cái hộp chứa object
      Các module
    Spring Boot
      Starter
      Tự cấu hình
      Server có sẵn
    Project shop
      Sáu bảng
      Hai mươi bài
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đọc một mạch, chưa cần nhớ hết. Mục tiêu là có **bản đồ** trong đầu, để những bài sau biết mình đang đứng ở đâu.
> 2. Mục 2 hơi dài nhưng đừng bỏ. Nhìn thấy cái cực của Java thuần thì sau này gặp mỗi tính năng của Spring, bạn biết ngay nó sinh ra để đỡ việc gì.
> 3. Khi dạy, vẽ hình nhà hàng ở phần câu chuyện lên bảng và giữ nguyên đó suốt khóa. Mỗi bài học xong thì chỉ vào hình: "hôm nay mình vừa làm chỗ này".

> [!NOTE]
> **Kiến thức cần có trước:** Java cơ bản và hướng đối tượng, nhất là [class và object](../../java-core/oop/01-class-and-object.md), [interface](../../java-core/oop/08-interface.md), [List và Map](../../java-core/collections/01-overview.md). **Không cần** biết gì về web hay Spring.
>
> **Về kết quả trong bài:** ví dụ Java thuần ở mục 2 chạy thật bằng JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Một cú bấm chuột đi những đâu?](#1-một-cú-bấm-chuột-đi-những-đâu)
2. [Thử viết máy chủ bằng Java thuần](#2-thử-viết-máy-chủ-bằng-java-thuần)
3. [Spring là gì?](#3-spring-là-gì)
4. [Cả một họ hàng](#4-cả-một-họ-hàng)
5. [Spring Boot thêm gì vào Spring?](#5-spring-boot-thêm-gì-vào-spring)
6. [Project sẽ xây: cửa hàng của An](#6-project-sẽ-xây-cửa-hàng-của-an)
7. [Lộ trình 20 bài](#7-lộ-trình-20-bài)
8. [Học thế nào để thật sự hiểu?](#8-học-thế-nào-để-thật-sự-hiểu)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Hiểu lầm thường gặp](#10-hiểu-lầm-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An bán bàn phím, chuột, tai nghe. Lúc đầu An bán qua tin nhắn: khách hỏi giá, An trả lời, khách gửi địa chỉ, An ghi vào sổ. Mỗi ngày năm đơn thì vui. Tới ngày năm mươi đơn thì bắt đầu loạn:

- Khách hỏi "còn hàng không", An phải chạy xuống kho đếm.
- Hai khách cùng mua cái tai nghe cuối cùng, An lỡ nhận cả hai đơn.
- Cuối tháng không biết lời bao nhiêu, vì sổ ghi lộn xộn.

An cần một **website bán hàng**. Và bạn là người xây nó.

Hãy tưởng tượng website như một **nhà hàng**:

| Ở nhà hàng | Ở website | Chúng ta làm ở bài |
| :--- | :--- | :---: |
| Khách ngồi ở bàn, xem thực đơn | Trình duyệt, điện thoại (**frontend**) | 18 |
| Người phục vụ nhận món, bưng đồ ăn ra | Giao thức **HTTP** và **controller** | 6, 7 |
| Bếp nấu theo công thức | **Service**, nơi chứa luật của cửa hàng | 8, 13 |
| Kho nguyên liệu | **Database** MySQL | 9, 10, 11 |
| Bảo vệ đứng ở cửa | **Bảo mật**, đăng nhập | 16 |
| Người quản lý: thuê người, phân việc, phát dụng cụ | **Spring** | 3, 4, 5 |

![Nhà hàng và website: khách là trình duyệt, người phục vụ là controller, bếp là service, kho là database, quản lý là Spring](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-01-restaurant.png)

Để ý dòng cuối. Spring **không nấu ăn, không bưng bê**. Nó là người quản lý: sáng sớm gọi đủ nhân viên tới, phát dụng cụ cho từng người, sắp ai làm việc với ai, rồi mở cửa đón khách. Giữ hình ảnh này, tới bài 3 bạn sẽ thấy nó đúng tới từng chi tiết.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Client** | Bên gửi yêu cầu: trình duyệt, app điện thoại | Khách |
| **Server (máy chủ)** | Chương trình luôn chạy, chờ yêu cầu và trả lời | Nhà hàng đang mở cửa |
| **Request / response** | Yêu cầu gửi đi / câu trả lời nhận về | Gọi món / món được bưng ra |
| **Frontend / backend** | Phần khách thấy / phần chạy trên máy chủ | Phòng ăn / bếp và kho |
| **API** | Danh sách những yêu cầu mà backend chịu nhận | Thực đơn |
| **Cổng (port)** | Con số để biết yêu cầu dành cho chương trình nào trên máy | Số phòng trong một tòa nhà |
| **Framework** | Bộ khung có sẵn, bạn điền phần của mình vào | Mặt bằng nhà hàng đã xây xong bếp, điện, nước |
| **Object (đối tượng)** | Thứ được tạo ra từ class, sống trong bộ nhớ | Một nhân viên cụ thể |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 3, 5, 6, 7 | Hiểu web chạy thế nào, Spring để làm gì, sắp xây gì |
| **Lần hai** | 2, 4, 8 | Thấy rõ từng việc Spring làm thay mình |
| **Khi ôn phỏng vấn** | 9, 10 | Kiểm tra lại, trả lời gọn các câu hỏi mở đầu buổi phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành).

---

## 1. Một cú bấm chuột đi những đâu?

### 1.1. Đi theo từng bước

Khách mở trang của An, bấm vào "Bàn phím cơ". Trong chưa tới nửa giây, chuyện này xảy ra:

```mermaid
sequenceDiagram
    participant K as Trình duyệt (client)
    participant S as Chương trình Java (server)
    participant D as MySQL (database)
    K->>S: 1. GET /api/products/1
    Note over S: 2. Hiểu yêu cầu: khách muốn xem sản phẩm số 1
    S->>D: 3. SELECT * FROM products WHERE id = 1
    D-->>S: 4. một dòng: 1, Bàn phím cơ, 890000, còn 12
    Note over S: 5. Đổi dòng đó thành JSON
    S-->>K: 6. 200 OK, {"id":1,"name":"Bàn phím cơ","price":890000}
    Note over K: 7. Vẽ lên màn hình
```

Đọc lại bằng lời:

1. Trình duyệt gửi một **request** (yêu cầu) tới máy chủ. Trong đó ghi rõ muốn gì: *lấy* (`GET`) *sản phẩm số 1* (`/api/products/1`).
2. Chương trình Java đang chạy ở máy chủ nhận được và hiểu ý.
3. Nó không nhớ sản phẩm trong đầu, nên đi hỏi database.
4. Database trả về một dòng dữ liệu.
5. Chương trình đổi dòng đó sang dạng mà trình duyệt đọc được, gọi là **JSON**.
6. Nó gửi **response** (câu trả lời) về, kèm con số `200` nghĩa là "mọi thứ ổn".
7. Trình duyệt vẽ ra cho khách xem.

**Khóa học này dạy bạn viết phần ở giữa**: chương trình Java nhận yêu cầu, xử lý theo luật của cửa hàng, nói chuyện với database, rồi trả lời. Phần đó gọi là **backend**.

### 1.2. Máy chủ là cái gì, ở đâu?

"Máy chủ" nghe to tát, nhưng thực ra nó chỉ là **một chương trình chạy mãi không dừng**, ngồi chờ yêu cầu. Trong lúc học, máy chủ và trình duyệt đều nằm **trên cùng cái laptop của bạn**:

```text
http://localhost:8080/api/products/1
└─┬─┘  └───┬───┘ └┬─┘└──────┬───────┘
  │        │      │         └── đường dẫn: muốn cái gì
  │        │      └── cổng 8080: gửi cho chương trình nào trên máy đó
  │        └── localhost: "chính máy này"
  └── cách nói chuyện: HTTP
```

Một máy tính chạy nhiều chương trình cùng lúc: web, MySQL, game. Làm sao yêu cầu tới đúng chỗ? Nhờ **cổng**. Ứng dụng của chúng ta sẽ ngồi ở cổng `8080`, còn MySQL ngồi ở cổng `3306`. Mỗi cổng chỉ một chương trình được ngồi. (Đó là lý do sau này bạn sẽ gặp lỗi "Port 8080 was already in use": bạn quên tắt bản cũ.)

### 1.3. Vì sao phải tách frontend và backend?

Vì **đừng bao giờ tin trình duyệt**. Mọi thứ trong trình duyệt đều nằm trên máy của khách, và khách sửa được hết. Nếu giá tiền do trình duyệt gửi lên, sẽ có người sửa `890000` thành `1` rồi bấm mua. Vì vậy:

- **Frontend** lo hiển thị cho đẹp, dễ dùng.
- **Backend** giữ luật và giữ dữ liệu. Giá bao nhiêu, còn hàng không, ai được sửa sản phẩm: backend quyết định.

Câu "đừng tin trình duyệt" sẽ quay lại ở bài 12, 13 và 16.

---

## 2. Thử viết máy chủ bằng Java thuần

Không cần Spring, Java đã có sẵn một máy chủ HTTP nhỏ. Hãy viết đúng chức năng "xem sản phẩm" bằng nó, để biết cảm giác **khi chưa có Spring**.

### 2.1. Code

```java
import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpServer;

import java.io.IOException;
import java.net.InetSocketAddress;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.charset.StandardCharsets;
import java.util.Map;

public class Main {
    record Product(int id, String name, long price) {
    }

    static final Map<Integer, Product> PRODUCTS = Map.of(          // tạm giữ trong bộ nhớ, chưa có database
            1, new Product(1, "Bàn phím cơ", 890_000),
            2, new Product(2, "Chuột không dây", 250_000));

    static void handle(HttpExchange exchange) throws IOException {
        int status;
        String body;
        String path = exchange.getRequestURI().getPath();          // "/api/products/1"
        try {
            if (!exchange.getRequestMethod().equals("GET")) {      // tự kiểm tra GET, POST...
                status = 405;
                body = "{\"error\":\"method not allowed\"}";
            } else {
                String idText = path.substring("/api/products/".length());     // tự cắt chuỗi lấy số 1
                Product p = PRODUCTS.get(Integer.parseInt(idText));            // tự đổi chữ thành số
                if (p == null) {
                    status = 404;
                    body = "{\"error\":\"not found\"}";
                } else {
                    status = 200;                                              // tự ghép JSON bằng tay
                    body = "{\"id\":" + p.id() + ",\"name\":\"" + p.name() + "\",\"price\":" + p.price() + "}";
                }
            }
        } catch (NumberFormatException e) {                        // tự đoán xem có thể hỏng ở đâu
            status = 400;
            body = "{\"error\":\"id must be a number\"}";
        }
        byte[] bytes = body.getBytes(StandardCharsets.UTF_8);
        exchange.getResponseHeaders().set("Content-Type", "application/json");
        exchange.sendResponseHeaders(status, bytes.length);
        exchange.getResponseBody().write(bytes);
        exchange.close();
    }

    public static void main(String[] args) throws Exception {
        HttpServer server = HttpServer.create(new InetSocketAddress(8081), 0);
        server.createContext("/api/products/", Main::handle);
        server.start();

        HttpClient browser = HttpClient.newHttpClient();           // giả làm trình duyệt để thử luôn
        for (String path : new String[]{"/api/products/1", "/api/products/9", "/api/products/abc"}) {
            HttpRequest request = HttpRequest.newBuilder(URI.create("http://localhost:8081" + path)).build();
            HttpResponse<String> response = browser.send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println("GET " + path + "  ->  " + response.statusCode() + " " + response.body());
        }
        server.stop(0);
    }
}
```

**Kết quả:**

```text
GET /api/products/1  ->  200 {"id":1,"name":"Bàn phím cơ","price":890000}
GET /api/products/9  ->  404 {"error":"not found"}
GET /api/products/abc  ->  400 {"error":"id must be a number"}
```

Nó **chạy đúng**. Vậy Spring để làm gì?

### 2.2. Đếm phần việc thật

Trong hơn 60 dòng đó, dòng nào là **việc của cửa hàng**? Chỉ có đúng một: `PRODUCTS.get(...)`, tìm sản phẩm theo mã. Mọi dòng còn lại là việc phục vụ: cắt đường dẫn, đổi kiểu, ghép JSON, chọn mã trạng thái, ghi byte ra.

Và đây mới chỉ là **một** chức năng, chưa có database. Kể tiếp những thứ còn thiếu:

| Việc phải tự làm | Nếu làm sai thì sao? |
| :--- | :--- |
| Phân biệt `/products`, `/products/1`, `/products/1/reviews`, rồi cả GET, POST, PUT, DELETE | Một chuỗi `if` dài vài trăm dòng |
| Đổi JSON thành object và ngược lại | Tên sản phẩm có dấu `"` là JSON vỡ |
| Nhiều khách vào cùng lúc | Khách sau chờ khách trước |
| Mở và đóng kết nối MySQL | Quên đóng một lần, vài giờ sau ứng dụng treo |
| Hai câu SQL phải cùng thành công hoặc cùng hủy | Trừ tiền rồi mà không có đơn hàng |
| Kiểm tra dữ liệu khách gửi lên | Giá âm, số lượng âm |
| Đăng nhập, phân quyền | Ai cũng xóa được sản phẩm |
| Địa chỉ database khác nhau ở máy mình và máy chủ thật | Sửa code mỗi lần đưa lên mạng |
| **Tạo và nối các object lại với nhau** | `new` khắp nơi, đổi một class phải sửa hai mươi chỗ |

Công ty nào làm web bằng Java cũng gặp **đúng** danh sách này. Viết đi viết lại một thứ ở mọi công ty thì phí. Vậy nên có người viết sẵn một lần cho tất cả. Đó là Spring.

---

## 3. Spring là gì?

### 3.1. Một câu, rồi hai phần

> **Spring là một framework giúp viết ứng dụng Java bằng cách lo hộ những việc phục vụ, để bạn chỉ viết việc của mình.**

Bên trong nó có hai phần, và nên hiểu theo đúng thứ tự này:

**Phần lõi: một cái hộp chứa object.** Tên chính thức là **IoC container**. Lúc ứng dụng khởi động, Spring tự tạo các object cần dùng (`ProductController`, `ProductService`...), nối chúng lại với nhau, và giữ trong hộp cho tới khi tắt. Bạn không viết `new` nữa. Đây là **trái tim** của Spring, mọi thứ khác đều dựng trên nó. Bài 3 và 4 dành riêng cho phần này.

**Phần ngoài: rất nhiều module.** Mỗi module lo một việc trong bảng ở mục 2.2: web, database, transaction, bảo mật. Vì chúng cũng là object nằm trong cái hộp đó, nên lắp vào nhau rất khớp.

![Trái tim của Spring là IoC container, bao quanh là các module web, data, transaction, security, test](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-01-spring-core.png)

### 3.2. Cùng chức năng đó, viết bằng Spring

Đây là toàn bộ chức năng ở mục 2, viết bằng Spring. Chưa cần hiểu từng dòng, bài 7 sẽ giải thích hết:

```java
@RestController
public class ProductController {

    private final ProductService service;

    public ProductController(ProductService service) {      // Spring tự đưa service vào
        this.service = service;
    }

    @GetMapping("/api/products/{id}")                       // Spring tự cắt đường dẫn, tự đổi sang số
    public Product getOne(@PathVariable int id) {
        return service.getById(id);                         // Spring tự đổi object thành JSON
    }
}
```

Bao nhiêu dòng là việc của cửa hàng? Gần như **tất cả**.

### 3.3. Framework khác thư viện ở chỗ nào?

Đây là câu hỏi phỏng vấn kinh điển, và cũng là chỗ để hiểu bản chất:

| | Thư viện (library) | Framework |
| :--- | :--- | :--- |
| Ai gọi ai? | **Bạn** gọi nó | **Nó** gọi bạn |
| Ai giữ hàm `main`? | Bạn | Bạn viết một dòng, rồi giao hết cho nó |
| Ví như | Cái búa: cần thì cầm lên | Căn nhà xây sẵn khung: bạn trang trí từng phòng |
| Ví dụ | `Math`, `LocalDate`, Gson | Spring, JUnit |

Nhìn lại `ProductController`: **không có dòng nào gọi `getOne(1)`**. Bạn chỉ viết ra và dán nhãn "ai vào `/api/products/{id}` thì chạy cái này". Tới lúc có khách, Spring tự gọi. Người ta gọi điều này là **đảo ngược quyền điều khiển** (*Inversion of Control*, viết tắt **IoC**). Chữ IoC trong "IoC container" chính là nó.

---

## 4. Cả một họ hàng

Nghe "học Spring" là nghe tới rất nhiều cái tên. Chúng quan hệ với nhau thế này:

| Tên | Lo việc gì | Gặp ở bài |
| :--- | :--- | :---: |
| **Spring Framework** | Phần gốc: container, web MVC, transaction, AOP | 3, 4, 7, 13, 15 |
| **Spring Boot** | Giúp **khởi đầu nhanh** và cấu hình gọn cho mọi thứ bên dưới | 2, 5, 20 |
| **Spring Data** | Nói chuyện với database mà gần như không viết SQL | 10, 11, 14 |
| **Spring Security** | Đăng nhập, phân quyền, chống tấn công | 16 |
| Spring Cloud | Nhiều ứng dụng nhỏ nói chuyện với nhau | [Phần nâng cao](../advanced/04-microservices.md) |
| Spring Batch | Xử lý hàng triệu dòng theo lô | [Phần nâng cao](../advanced/03-spring-batch.md) |

**Hibernate, Tomcat, Jackson** thì sao? Chúng **không phải** của Spring. Đó là những thư viện nổi tiếng có từ trước, và Spring **dùng** chúng thay vì viết lại:

- **Tomcat**: chương trình ngồi chờ ở cổng 8080, nhận request.
- **Jackson**: đổi object thành JSON và ngược lại.
- **Hibernate**: đổi object thành dòng trong bảng và ngược lại.
- **HikariCP**: giữ sẵn một số kết nối tới database.

> Hiểu được ranh giới này rất có ích khi gặp lỗi. Lỗi có chữ `org.hibernate` thì tìm về database. Có chữ `com.fasterxml.jackson` hay `tools.jackson` thì tìm về JSON.

---

## 5. Spring Boot thêm gì vào Spring?

### 5.1. Hồi chỉ có Spring

Spring ra đời đầu những năm 2000. Nó giải quyết được bảng ở mục 2.2, nhưng **khởi đầu** một project thì rất nản:

1. Tự tìm khoảng hai mươi thư viện, tự chọn phiên bản sao cho không chọi nhau.
2. Viết vài file cấu hình dài để khai báo: đây là cái đọc JSON, đây là kết nối database, đây là cái quản lý transaction...
3. Cài riêng một Tomcat, đóng gói code thành file `.war`, chép vào thư mục của Tomcat.

Người mới mất cả tuần mới thấy được chữ "Hello". Và project nào cũng phải làm lại **y hệt** từng ấy bước.

### 5.2. Spring Boot làm hộ phần y hệt đó

Năm 2014, Spring Boot ra đời với ý tưởng: *phần lớn mọi người cấu hình giống nhau, vậy hãy cấu hình sẵn, ai cần khác thì sửa*.

| Cực ở chỗ nào | Spring Boot giải quyết bằng | Học ở bài |
| :--- | :--- | :---: |
| Tìm thư viện, chọn phiên bản | **Starter**: một cái tên, kéo về cả bộ đã khớp nhau | 2 |
| Viết cấu hình dài | **Auto-configuration**: thấy có thư viện nào thì tự cấu hình cho thư viện đó | 5 |
| Cài Tomcat riêng | **Server nhúng sẵn**: chạy hàm `main` là có web | 2 |
| Mỗi môi trường một cấu hình | Một file **`application.properties`** | 5 |

> **Câu phải nhớ:** Spring Boot **không thay thế** Spring. Nó là lớp vỏ giúp dùng Spring nhanh hơn. Mọi khái niệm quan trọng (bean, DI, transaction, AOP) đều là của **Spring**. Vì vậy khóa này dạy kỹ Spring ở bên trong, không chỉ dạy bấm nút của Boot.

### 5.3. Phiên bản

| Mốc | Chuyện gì |
| :--- | :--- |
| Spring Framework 1.0 (2004) | Bắt đầu |
| Spring Boot 1.0 (2014) | Hết thời cấu hình dài lê thê |
| Spring Boot 3.0 (2022) | Bắt buộc Java 17, đổi `javax.*` thành `jakarta.*` |
| Spring Boot 4.0 (2025) | Đi cùng Spring Framework 7 |
| **Spring Boot 4.2** | Bản dùng trong khóa này |

Đọc bài cũ trên mạng mà thấy `import javax.persistence...` thì biết ngay bài đó viết trước 2022, chép về sẽ không chạy.

---

## 6. Project sẽ xây: cửa hàng của An

### 6.1. Cửa hàng cần làm được gì?

| Người dùng | Làm được |
| :--- | :--- |
| **Khách vãng lai** | Xem sản phẩm, tìm kiếm, lọc theo danh mục và giá, xem phí giao hàng |
| **Khách đã đăng nhập** | Đặt hàng, xem đơn của mình, hủy đơn |
| **Quản lý (An)** | Thêm, sửa, ẩn sản phẩm, tải ảnh lên, đổi trạng thái đơn, xem doanh thu |
| **Hệ thống tự làm** | Trừ kho khi có đơn, không bán quá số hàng còn, gửi thư xác nhận, tự hủy đơn bỏ quên |

### 6.2. Dữ liệu nằm trong mấy bảng?

```mermaid
erDiagram
    CATEGORIES ||--o{ PRODUCTS : "chứa"
    USERS ||--o{ ORDERS : "đặt"
    ORDERS ||--|{ ORDER_ITEMS : "gồm"
    PRODUCTS ||--o{ ORDER_ITEMS : "được mua trong"
    CATEGORIES {
        bigint id PK
        varchar name
    }
    PRODUCTS {
        bigint id PK
        varchar name
        bigint price
        int stock
        bigint category_id FK
    }
    USERS {
        bigint id PK
        varchar email
        varchar password_hash
        varchar role
    }
    ORDERS {
        bigint id PK
        bigint user_id FK
        varchar status
        bigint total
        datetime created_at
    }
    ORDER_ITEMS {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        int quantity
        bigint unit_price
    }
```

Đọc hình: một danh mục chứa nhiều sản phẩm; một người đặt nhiều đơn; một đơn gồm nhiều dòng hàng, mỗi dòng ghi mua sản phẩm nào, mấy cái, **giá lúc mua**. Vì sao phải ghi lại giá lúc mua khi bảng sản phẩm đã có giá? Hãy tự nghĩ, bài 13 sẽ trả lời.

### 6.3. Bên trong ứng dụng

![Kiến trúc project shop: trình duyệt, lớp bảo mật, controller, service, repository, MySQL, và Spring container bao quanh](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-01-architecture.png)

Request đi từ trên xuống, câu trả lời đi ngược lên. Mỗi tầng một việc, và mỗi tầng ứng với vài bài học. Cái khung lớn bao quanh tất cả là **Spring container**: nó tạo ra mọi ô trong hình và nối chúng lại.

### 6.4. Công cụ

| Dùng gì | Để làm gì | Cài ở |
| :--- | :--- | :--- |
| **JDK 21** | Chạy và biên dịch Java | Bài 2 |
| **IntelliJ IDEA** | Viết code | Bài 2 |
| **MySQL 8** | Giữ dữ liệu | Bài 9 |
| **Postman** | Gửi thử request khi chưa có giao diện | Bài 6 |
| **Git** | Lưu lại từng bước, hỏng thì quay về | Bài 2 |

---

## 7. Lộ trình 20 bài

Mỗi bài đều có **lý thuyết** và **thực hành ngay trên project**. Cột cuối là thứ project có thêm sau bài đó:

![Lộ trình 20 bài chia năm chặng: hiểu Spring, làm web, nối database, làm cho chắc, đưa ra ngoài](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-01-roadmap.png)

| Chặng | Bài | Lý thuyết cốt lõi | Project có thêm |
| :--- | :--- | :--- | :--- |
| **A. Hiểu Spring** | 1. Bức tranh toàn cảnh | Web, framework, Spring, Boot | Bản thiết kế |
| | 2. [Tạo project](./02-project-setup.md) | Maven, starter, chuyện gì xảy ra khi chạy | Project `shop` chạy được |
| | 3. [IoC và DI](./03-ioc-and-di.md) | Tự viết một container nhỏ để hiểu bản chất | Tính phí giao hàng |
| | 4. [Bean từ A tới Z](./04-beans.md) | Quét, chọn bean, scope, vòng đời | Nhiều cách giao hàng |
| | 5. [Tự cấu hình](./05-auto-configuration.md) | Vì sao Boot "tự biết" | Cấu hình riêng của shop, profile |
| **B. Làm web** | 6. [HTTP và REST](./06-http-and-rest.md) | Tự viết máy chủ bằng socket | Bản thiết kế API |
| | 7. [Spring MVC](./07-spring-mvc.md) | `DispatcherServlet`, JSON | Thêm, sửa, xóa, xem sản phẩm |
| | 8. [Chia ba lớp](./08-layered-architecture.md) | Controller, service, repository, DTO | Sắp lại code cho gọn |
| **C. Nối database** | 9. [MySQL và JDBC](./09-mysql-and-jdbc.md) | Kết nối, connection pool | Tắt máy vẫn còn dữ liệu |
| | 10. [Spring Data JPA](./10-spring-data-jpa.md) | Entity, persistence context | Bỏ được phần lớn SQL |
| | 11. [Quan hệ và Flyway](./11-relationships-and-flyway.md) | Khóa ngoại, lazy, N+1 | Danh mục sản phẩm |
| **D. Làm cho chắc** | 12. [Kiểm tra và báo lỗi](./12-validation-and-error-handling.md) | Validation, xử lý lỗi một chỗ | Lỗi rõ ràng, tiếng Việt |
| | 13. [Đặt hàng](./13-orders-and-transactions.md) | Transaction, khóa | Đặt hàng, trừ kho, không bán quá |
| | 14. [Tìm kiếm và báo cáo](./14-searching-and-reporting.md) | Truy vấn động, phân trang | Tìm, lọc, doanh thu |
| | 15. [Filter và AOP](./15-filters-and-aop.md) | Proxy, bản chất của `@Transactional` | Ghi log, đo giờ |
| | 16. [Bảo mật và JWT](./16-security-and-jwt.md) | Xác thực, phân quyền | Đăng nhập, quyền quản lý |
| **E. Đưa ra ngoài** | 17. [Việc chạy nền](./17-background-work.md) | Sự kiện, bất đồng bộ, hẹn giờ, cache | Thư xác nhận, tự hủy đơn, ảnh |
| | 18. [Trang bán hàng](./18-storefront.md) | Frontend gọi API thế nào | Giao diện mua hàng |
| | 19. [Kiểm thử](./19-testing.md) | Unit test, integration test | Bộ test tự chạy |
| | 20. [Đưa lên máy chủ](./20-deployment.md) | Docker, giám sát | Chạy bằng một lệnh |

**Học xong 20 bài rồi học gì tiếp?** Năm nhóm bài chuyên sâu trong repo này, mỗi nhóm đào kỹ một mảng: [Spring Core](../core/01-constructor-injection.md), [Dữ liệu](../data/01-entity-manager-and-persistence-context.md), [Web](../web/01-spring-mvc-and-thymeleaf.md), [Bảo mật](../security/01-security-internals.md), [Nâng cao](../advanced/01-rabbitmq.md). Trong từng bài của khóa này đều có chỉ đường tới bài chuyên sâu tương ứng. Lần đầu học thì **đừng rẽ**, đi hết 20 bài trước đã.

---

## 8. Học thế nào để thật sự hiểu?

1. **Gõ tay, đừng chép.** Gõ sai một chữ rồi tự tìm ra lỗi dạy bạn nhiều hơn đọc mười trang.
2. **Chạy sau mỗi bước.** Mỗi bước trong bài đều ghi rõ phải thấy gì. Chưa thấy đúng thì đừng đi tiếp.
3. **Cố tình làm hỏng.** Xóa một annotation, đổi tên một phương thức, tắt MySQL, rồi đọc lỗi. Lần sau gặp lỗi thật bạn sẽ nhận ra ngay.
4. **Hỏi "ai gọi dòng này?"** với mỗi phương thức mình viết. Trả lời được là đang hiểu bản chất.
5. **Lưu bằng Git cuối mỗi bài.** Bài 2 chỉ cách làm. Hỏng thì quay về bài trước, không sợ gì cả.

> Mỗi bài cần khoảng hai tới bốn giờ nếu vừa đọc vừa gõ. Một tuần ba bài là tốc độ thoải mái.

---

## 9. Đoán kết quả

### 9.1. Ai gọi ai?

Trong `ProductController` ở mục 3.2, constructor `ProductController(ProductService service)` được ai gọi, và lúc nào?

<details>
<summary><b>Xem đáp án</b></summary>

**Spring gọi**, đúng **một lần**, lúc ứng dụng khởi động, trước khi có khách nào vào. Còn `getOne` thì được gọi **mỗi khi** có request tới `/api/products/{id}`. Hai thời điểm khác nhau này rất quan trọng, bài 4 sẽ nói kỹ.

</details>

### 9.2. Tắt trình duyệt

Khách tắt trình duyệt. Chương trình Java trên máy chủ có tắt theo không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** Máy chủ là chương trình riêng, chạy mãi. Nó còn đang phục vụ những khách khác. Trong lúc học cũng vậy: đóng tab trình duyệt không làm ứng dụng dừng, phải bấm nút dừng trong IntelliJ.

</details>

### 9.3. Tên sản phẩm có dấu ngoặc kép

Ở ví dụ Java thuần mục 2.1, nếu tên sản phẩm là `Màn hình 24"` thì khách nhận được gì?

<details>
<summary><b>Xem đáp án</b></summary>

Nhận được `{"id":3,"name":"Màn hình 24"","price":...}`. Dấu `"` trong tên bị hiểu là hết chuỗi, nên đây **không còn là JSON hợp lệ**, trình duyệt đọc vào là lỗi. Jackson tự đổi thành `\"` nên không bị. Đây là một trong những việc "nhỏ" mà tự làm rất dễ sai.

</details>

---

## 10. Hiểu lầm thường gặp

| # | Hiểu lầm | Thật ra |
| :---: | :--- | :--- |
| 1 | Spring và Spring Boot là hai thứ để chọn một | Boot chạy **trên** Spring. Dùng Boot là đang dùng Spring |
| 2 | Học Spring Boot thì khỏi cần biết Spring | Mọi lỗi khó đều nằm ở phần Spring bên trong |
| 3 | Spring là ngôn ngữ khác | Vẫn là Java. Annotation chỉ là nhãn dán lên code Java |
| 4 | Annotation tự chạy | Annotation **không làm gì cả**. Spring đọc nó rồi mới làm |
| 5 | Máy chủ phải là một cái máy to | Là một chương trình. Laptop của bạn cũng làm máy chủ được |
| 6 | Backend trả về trang HTML đẹp | Ngày nay thường trả về **dữ liệu** JSON, giao diện tự vẽ |
| 7 | Cần giỏi SQL, HTTP, Linux rồi mới học được | Học tới đâu bù tới đó, mỗi bài đều giải thích phần cần dùng |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **Backend** là chương trình chạy mãi trên máy chủ: nhận request, áp dụng luật, hỏi database, trả response.
> - Viết bằng **Java thuần** thì được, nhưng chín phần mười code là việc phục vụ, không phải việc của mình.
> - **Spring** lo hộ phần đó. Trái tim của nó là **IoC container**: cái hộp tạo object và nối chúng lại.
> - **Framework gọi code của bạn**, còn thư viện thì bạn gọi nó.
> - **Spring Boot** giúp khởi đầu nhanh: starter, tự cấu hình, server có sẵn. Nó không thay thế Spring.
> - **Tomcat, Jackson, Hibernate** là thư viện độc lập mà Spring dùng.
> - Khóa này xây **một** project bán hàng với MySQL, mỗi bài thêm một phần.

**Trả lời phỏng vấn trong 30 giây:** *"Spring là framework Java mà phần lõi là IoC container, tức là nơi tạo và quản lý các object của ứng dụng, tự đưa object này vào object kia. Trên nền đó có các module cho web, truy cập dữ liệu, transaction, bảo mật. Spring Boot xây trên Spring, giúp khởi đầu nhanh nhờ starter gom sẵn thư viện, tự động cấu hình theo những gì có trong project, và nhúng sẵn Tomcat nên chỉ cần chạy hàm main."*

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 12.1. Dễ: Vẽ lại đường đi

Không nhìn bài, vẽ ra giấy đường đi khi khách bấm "Đặt hàng": từ trình duyệt tới database rồi quay về. Ghi rõ ai làm gì ở mỗi chặng.

<details>
<summary><b>Gợi ý</b></summary>

Giống mục 1.1, nhưng lần này là **gửi dữ liệu lên** và database phải **ghi** chứ không chỉ đọc. Nghĩ thêm: những gì phải kiểm tra trước khi ghi?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. Trình duyệt gửi `POST /api/orders`, kèm danh sách hàng, địa chỉ.
2. Backend xem khách đã đăng nhập chưa.
3. Kiểm tra dữ liệu: có hàng nào không, số lượng có dương không.
4. Hỏi database: từng sản phẩm còn đủ hàng không, giá hiện tại bao nhiêu. (Không dùng giá trình duyệt gửi lên.)
5. Trừ kho, ghi đơn hàng, ghi từng dòng hàng. Ba việc này phải **cùng thành công hoặc cùng hủy**.
6. Trả về `201 Created` kèm mã đơn.
7. Gửi thư xác nhận, làm sau cũng được, không bắt khách chờ.

Bạn vừa tự viết ra gần đủ nội dung của bài 12, 13, 16 và 17.

</details>

### 12.2. Vừa: Thêm một sản phẩm vào máy chủ thuần

Chép ví dụ mục 2.1 vào một file `Main.java` và chạy. Sau đó thêm đường dẫn `/api/products` (không có số) trả về **danh sách** mọi sản phẩm. Đếm xem phải viết thêm bao nhiêu dòng, và bao nhiêu dòng trong đó là việc của cửa hàng.

<details>
<summary><b>Gợi ý</b></summary>

Đăng ký thêm một `createContext("/api/products", ...)`. Phải tự ghép dấu `[`, dấu phẩy giữa các phần tử (nhưng không có phẩy ở cuối), rồi dấu `]`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import com.sun.net.httpserver.HttpServer;

import java.net.InetSocketAddress;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.charset.StandardCharsets;
import java.util.List;

public class Main {
    record Product(int id, String name, long price) {
    }

    public static void main(String[] args) throws Exception {
        List<Product> products = List.of(new Product(1, "Bàn phím cơ", 890_000), new Product(2, "Chuột không dây", 250_000));
        HttpServer server = HttpServer.create(new InetSocketAddress(8081), 0);
        server.createContext("/api/products", exchange -> {
            StringBuilder json = new StringBuilder("[");
            for (Product p : products) {
                if (json.length() > 1) {
                    json.append(",");                                    // phẩy ở giữa, không ở cuối
                }
                json.append("{\"id\":").append(p.id()).append(",\"name\":\"").append(p.name())
                        .append("\",\"price\":").append(p.price()).append("}");
            }
            byte[] bytes = json.append("]").toString().getBytes(StandardCharsets.UTF_8);
            exchange.getResponseHeaders().set("Content-Type", "application/json");
            exchange.sendResponseHeaders(200, bytes.length);
            exchange.getResponseBody().write(bytes);
            exchange.close();
        });
        server.start();
        HttpRequest request = HttpRequest.newBuilder(URI.create("http://localhost:8081/api/products")).build();
        System.out.println(HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString()).body());
        server.stop(0);
    }
}
```

**Kết quả:**

```text
[{"id":1,"name":"Bàn phím cơ","price":890000},{"id":2,"name":"Chuột không dây","price":250000}]
```

Khoảng mười lăm dòng để làm một việc mà Spring chỉ cần `return service.getAll();`.

</details>

### 12.3. Khó: Tự thiết kế

Chọn một cửa hàng khác mà bạn quen: tiệm sách, quán trà sữa, tiệm hoa. Viết ra: ba loại người dùng và việc họ làm được, bốn tới sáu bảng cùng quan hệ, và năm luật mà backend phải giữ (ví dụ "không bán quá số hàng còn").

<details>
<summary><b>Gợi ý</b></summary>

Bắt đầu từ **luật** thì dễ hơn từ bảng. Nghĩ tới những chuyện có thể sai: khách gian lận, hai người cùng lúc, nhập nhầm.

</details>

<details>
<summary><b>Lời giải</b></summary>

Ví dụ với quán trà sữa:

- **Người dùng:** khách (gọi món, xem đơn), nhân viên pha chế (xem đơn chờ, đánh dấu xong), chủ quán (sửa thực đơn, xem doanh thu).
- **Bảng:** `drinks`, `toppings`, `users`, `orders`, `order_items` (kèm size, đường, đá), `order_item_toppings` (vì một ly có nhiều topping và một topping có trong nhiều ly).
- **Luật:** giá tính ở backend theo size và topping; tối đa ba topping mỗi ly; đơn đã pha thì không hủy được; chỉ chủ quán sửa giá; ngoài giờ mở cửa thì không nhận đơn.

Giữ lại bản thiết kế này. Đi hết khóa, hãy tự xây nó từ đầu mà không nhìn bài. Đó là cách chắc chắn nhất để biết mình đã hiểu.

</details>

---

## 13. Câu hỏi ôn tập

### Web hoạt động

<details>
<summary><b>Câu 1:</b> Client và server là gì?</summary>

Client là bên gửi yêu cầu, như trình duyệt hay app. Server là chương trình luôn chạy, nhận yêu cầu và trả lời.

</details>

<details>
<summary><b>Câu 2:</b> Kể đường đi khi khách xem một sản phẩm.</summary>

Trình duyệt gửi request, backend nhận và hiểu, hỏi database, đổi kết quả thành JSON, gửi response về, trình duyệt vẽ lên màn hình.

</details>

<details>
<summary><b>Câu 3:</b> <code>localhost</code> và <code>8080</code> trong địa chỉ có nghĩa gì?</summary>

`localhost` là chính máy này. `8080` là cổng, để biết yêu cầu dành cho chương trình nào trên máy.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao gặp lỗi "Port 8080 was already in use"?</summary>

Một cổng chỉ một chương trình được giữ. Thường là do quên tắt bản đang chạy trước đó.

</details>

<details>
<summary><b>Câu 5:</b> Frontend và backend khác nhau thế nào?</summary>

Frontend là phần khách nhìn thấy, chạy trên máy khách. Backend chạy trên máy chủ, giữ luật và dữ liệu.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao backend không được tin giá tiền do trình duyệt gửi lên?</summary>

Mọi thứ trong trình duyệt đều sửa được. Backend phải tự lấy giá từ database.

</details>

<details>
<summary><b>Câu 7:</b> API là gì?</summary>

Là danh sách những yêu cầu mà backend chịu nhận, cùng cách gửi và dạng trả lời.

</details>

### Vì sao cần Spring

<details>
<summary><b>Câu 8:</b> Viết web bằng Java thuần được không?</summary>

Được, Java có sẵn máy chủ HTTP nhỏ. Nhưng phải tự lo cắt đường dẫn, JSON, nhiều khách cùng lúc, kết nối database, bảo mật.

</details>

<details>
<summary><b>Câu 9:</b> Kể ba việc phục vụ mà Spring làm thay.</summary>

Đưa request tới đúng phương thức, đổi object thành JSON, quản lý transaction. Ngoài ra còn tạo và nối các object.

</details>

<details>
<summary><b>Câu 10:</b> Spring là gì?</summary>

Là framework Java lo hộ những việc lặp lại khi viết ứng dụng, với phần lõi là một container quản lý các object.

</details>

<details>
<summary><b>Câu 11:</b> Trái tim của Spring là gì?</summary>

IoC container: nơi tạo ra các object, đưa object này vào object kia, và giữ chúng suốt thời gian ứng dụng chạy.

</details>

<details>
<summary><b>Câu 12:</b> Framework khác thư viện ở điểm nào?</summary>

Thư viện thì mình gọi nó. Framework thì nó gọi code của mình, mình chỉ điền phần còn trống.

</details>

<details>
<summary><b>Câu 13:</b> IoC nghĩa là gì?</summary>

Inversion of Control, đảo ngược quyền điều khiển: thay vì mình quyết định lúc nào tạo và gọi, framework quyết định.

</details>

<details>
<summary><b>Câu 14:</b> Annotation có tự làm gì không?</summary>

Không. Nó chỉ là nhãn dán lên code. Spring đọc nhãn đó rồi mới hành động.

</details>

### Hệ sinh thái

<details>
<summary><b>Câu 15:</b> Spring Framework và Spring Boot quan hệ thế nào?</summary>

Spring Boot xây trên Spring Framework, giúp khởi đầu và cấu hình nhanh. Nó không thay thế Spring.

</details>

<details>
<summary><b>Câu 16:</b> Trước khi có Spring Boot, bắt đầu một project Spring cực ở chỗ nào?</summary>

Phải tự tìm và khớp phiên bản thư viện, viết nhiều file cấu hình, và cài riêng Tomcat để chạy.

</details>

<details>
<summary><b>Câu 17:</b> Starter là gì?</summary>

Một tên thư viện kéo theo cả bộ thư viện hay dùng chung, phiên bản đã khớp với nhau.

</details>

<details>
<summary><b>Câu 18:</b> Auto-configuration là gì?</summary>

Spring Boot nhìn những thư viện có trong project rồi tự cấu hình cho chúng, mình chỉ sửa chỗ cần khác.

</details>

<details>
<summary><b>Câu 19:</b> Spring Data lo việc gì?</summary>

Giúp đọc ghi database mà gần như không phải viết SQL.

</details>

<details>
<summary><b>Câu 20:</b> Spring Security lo việc gì?</summary>

Đăng nhập, phân quyền và chống một số kiểu tấn công.

</details>

<details>
<summary><b>Câu 21:</b> Tomcat có phải của Spring không?</summary>

Không. Đó là máy chủ web độc lập mà Spring Boot nhúng sẵn vào ứng dụng.

</details>

<details>
<summary><b>Câu 22:</b> Jackson và Hibernate làm gì?</summary>

Jackson đổi object thành JSON và ngược lại. Hibernate đổi object thành dòng trong bảng và ngược lại.

</details>

<details>
<summary><b>Câu 23:</b> Thấy <code>import javax.persistence</code> trong một bài viết thì biết điều gì?</summary>

Bài đó viết cho Spring Boot trước bản 3. Từ bản 3, tên đổi thành `jakarta.persistence`.

</details>

### Project

<details>
<summary><b>Câu 24:</b> Project trong khóa này có những loại người dùng nào?</summary>

Khách vãng lai xem hàng, khách đăng nhập đặt hàng, và quản lý thêm sửa sản phẩm, xử lý đơn.

</details>

<details>
<summary><b>Câu 25:</b> Kể các bảng chính của cửa hàng.</summary>

`categories`, `products`, `users`, `orders`, `order_items`.

</details>

<details>
<summary><b>Câu 26:</b> Quan hệ giữa <code>orders</code> và <code>order_items</code> là gì?</summary>

Một đơn có nhiều dòng hàng, mỗi dòng thuộc đúng một đơn.

</details>

<details>
<summary><b>Câu 27:</b> Request đi qua những tầng nào trong ứng dụng?</summary>

Lớp bảo mật, controller, service, repository, rồi tới MySQL. Câu trả lời đi ngược lại.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao dùng một project xuyên suốt thay vì ví dụ rời?</summary>

Mỗi khái niệm có chỗ dùng thật, thấy được các phần nối với nhau thế nào, và cuối cùng có một sản phẩm hoàn chỉnh.

</details>

<details>
<summary><b>Câu 29:</b> Cách học nào giúp hiểu bản chất?</summary>

Gõ tay, chạy sau mỗi bước, cố tình làm hỏng để đọc lỗi, và luôn hỏi ai gọi dòng code này.

</details>

<details>
<summary><b>Câu 30:</b> Spring Boot 4 cần Java phiên bản mấy trở lên?</summary>

Java 17 trở lên. Khóa này dùng Java 21.

</details>

---

| [« Phần DevOps: Docker](../../devops/docker/09-deployment-and-ci-cd.md) | [Về đầu trang](#bài-1-bức-tranh-toàn-cảnh-spring-boot-overview) | [Bài 2: Tạo project »](./02-project-setup.md) |
| :--- | :---: | ---: |
