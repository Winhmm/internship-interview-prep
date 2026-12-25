# Bài 2: Web nói chuyện với nhau thế nào? (HTTP, REST and JSON)

> **Spring Boot · Căn bản · Bài 2/15**
>
> Spring Boot nhận yêu cầu và trả lời, nhưng yêu cầu trông ra sao? Nhiều bạn viết được controller mà gặp lỗi 400, 405, 415 thì không biết bắt đầu từ đâu. Bài này mở "phong bì" ra cho bạn xem bên trong có gì. Hiểu bài này, các bài sau sẽ nhẹ đi một nửa.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể được một yêu cầu và một câu trả lời HTTP gồm những gì
- [x] Chọn đúng GET, POST, PUT, PATCH, DELETE
- [x] Nhìn mã 200, 201, 400, 404, 500 là biết chuyện gì xảy ra
- [x] Đọc và viết được JSON
- [x] Đặt địa chỉ cho một REST API gọn gàng, đúng quy ước

**Bản đồ bài học:**

```mermaid
mindmap
  root((HTTP))
    Yêu cầu
      Phương thức
      Địa chỉ
      Header
      Body
    Trả lời
      Mã trạng thái
      Header
      Body
    JSON
      Object
      Mảng
      Đổi từ Java
    REST
      Danh từ
      Số nhiều
    Công cụ
      Trình duyệt
      curl
      Postman
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chạy server mẫu ở mục 2, rồi gõ từng yêu cầu trong bài. Đoán **mã trạng thái** trước khi bấm Enter.
> 2. Khi dạy, cho hai bạn đóng vai trình duyệt và server, chuyền nhau tờ giấy ghi yêu cầu. Thiếu thông tin là server được quyền trả giấy lại kèm mã lỗi.
> 3. Mở một trang web bất kỳ, bấm `F12`, chọn tab **Network** rồi tải lại trang. Mọi thứ trong bài hiện ra ở đó.

> [!NOTE]
> **Kiến thức cần có trước:** đã đọc [bài 1](./01-overview.md) và có JDK 21 trên máy. Bài này **chưa dùng Spring**, để bạn nhìn rõ những gì Spring sẽ làm giúp sau này.
>
> **Cách đọc khung lệnh:** dòng bắt đầu bằng `$` là lệnh bạn gõ (**không gõ dấu `$`**), các dòng còn lại là kết quả thật máy in ra.
>
> **Dùng Windows:** dấu nháy trong PowerShell xử lý khác Linux, nên các lệnh `curl` có gửi JSON hay bị lỗi. Hãy dùng **Postman** (mục 8) cho dễ, hoặc gõ trong **Git Bash**.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Hỏi và đáp](#1-hỏi-và-đáp)
2. [Server để thực hành](#2-server-để-thực-hành)
3. [Mở phong bì ra xem](#3-mở-phong-bì-ra-xem)
4. [Năm phương thức](#4-năm-phương-thức)
5. [Mã trạng thái](#5-mã-trạng-thái)
6. [JSON](#6-json)
7. [Đặt địa chỉ kiểu REST](#7-đặt-địa-chỉ-kiểu-rest)
8. [Công cụ gửi yêu cầu](#8-công-cụ-gửi-yêu-cầu)
9. [Hai từ khó hay bị hỏi](#9-hai-từ-khó-hay-bị-hỏi)
10. [Ví dụ tổng hợp: thiết kế API cho thư viện](#10-ví-dụ-tổng-hợp-thiết-kế-api-cho-thư-viện)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán cà phê của An có quy định: khách **không được** vào quầy. Muốn gì thì ghi vào **phiếu** rồi đưa cho nhân viên.

Phiếu có bốn phần: *muốn làm gì* (gọi món, đổi món, hủy món), *bàn số mấy*, *ghi chú* (ít đường, mang về), và *nội dung*.

Nhân viên làm xong thì trả lại một **khay**, trên khay luôn có một **thẻ màu**: xanh là xong rồi, vàng là phiếu ghi sai mời ghi lại, đỏ là quán đang trục trặc, xin lỗi khách. Nhìn thẻ là biết kết quả, chưa cần nhìn vào ly.

![Khách ghi phiếu gồm bốn phần, nhân viên trả khay kèm thẻ màu xanh, vàng hoặc đỏ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/02-story.png)

Tờ phiếu là **HTTP request**. Khay là **HTTP response**. Thẻ màu là **mã trạng thái**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **HTTP** | Quy ước để trình duyệt và server hiểu nhau | Mẫu phiếu chung của quán |
| **Client** | Bên gửi yêu cầu: trình duyệt, ứng dụng điện thoại | Khách |
| **Server** | Bên nhận và trả lời | Nhân viên quầy |
| **Request** | Yêu cầu | Tờ phiếu |
| **Response** | Câu trả lời | Cái khay |
| **Header** | Thông tin kèm theo, không phải nội dung chính | Phần ghi chú trên phiếu |
| **Body** | Nội dung chính | Món ăn trong khay |
| **JSON** | Cách viết dữ liệu bằng chữ, máy nào cũng đọc được | Cách ghi món mà mọi chi nhánh đều hiểu |
| **API** | Danh sách những gì có thể yêu cầu | Thực đơn |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 5 | Hiểu yêu cầu và trả lời, chọn đúng phương thức, đọc được mã trạng thái |
| **Lần hai** | 6, 7, 8 | Gửi dữ liệu đúng chỗ, đặt địa chỉ đẹp, dùng thành thạo Postman |
| **Khi ôn phỏng vấn** | 9 | Trả lời câu hỏi về idempotent, stateless |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Hỏi và đáp

Mọi thứ trên web đều là **một câu hỏi, một câu trả lời**. Server không bao giờ tự nhiên gửi gì cho bạn, nó chỉ trả lời khi được hỏi.

![Client gửi request gồm phương thức, địa chỉ, header, body. Server trả response gồm mã trạng thái, header, body](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/02-request-response.png)

Mở một trang web là trình duyệt hỏi hàng chục câu như vậy: hỏi trang HTML, hỏi từng tấm ảnh, hỏi danh sách sản phẩm...

**Một địa chỉ gồm những phần nào?**

```text
http://localhost:8080/api/books?maxPrice=50000
└┬─┘   └───┬───┘ └┬─┘└───┬────┘ └──────┬─────┘
cách nói  máy nào cổng  đường dẫn     tham số
```

| Phần | Trong ví dụ | Nghĩa |
| :--- | :--- | :--- |
| Giao thức | `http` | Cách nói chuyện. `https` là bản có mã hóa |
| Máy chủ | `localhost` | Máy nào. `localhost` là chính máy bạn |
| Cổng | `8080` | Chương trình nào trên máy đó |
| Đường dẫn | `/api/books` | Muốn thứ gì |
| Tham số | `maxPrice=50000` | Điều kiện kèm theo, sau dấu `?` |

---

## 2. Server để thực hành

Tạo file `BookServer.java` ở một thư mục trống. Đây là một server quản lý sách, viết bằng Java thuần, **không cần thư viện nào**.

<details>
<summary><b>Bấm để mở <code>BookServer.java</code></b> (chép nguyên, không cần hiểu)</summary>

```java
import com.sun.net.httpserver.*;
import java.net.InetSocketAddress;
import java.util.*;
import java.util.regex.*;

public class BookServer {
    record Book(int id, String title, int price) {
        String json() { return "{\"id\":" + id + ",\"title\":\"" + title + "\",\"price\":" + price + "}"; }
    }

    static final Map<Integer, Book> books = new TreeMap<>();
    static int nextId = 1;

    static Book save(int id, String title, int price) {
        Book book = new Book(id, title, price);
        books.put(id, book);
        return book;
    }

    public static void main(String[] args) throws Exception {
        save(nextId++, "Dế Mèn phiêu lưu ký", 45000);
        save(nextId++, "Tắt đèn", 38000);
        save(nextId++, "Số đỏ", 62000);
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 0);
        server.createContext("/", BookServer::handle);
        server.start();
        System.out.println("Server ready at http://localhost:8080/api/books");
    }

    static void handle(HttpExchange ex) {
        try {
            String method = ex.getRequestMethod();
            Matcher path = Pattern.compile("/api/books(?:/(\\d+))?").matcher(ex.getRequestURI().getPath());
            if (!path.matches()) { send(ex, 404, error("no such address")); return; }

            if (path.group(1) == null) {                                   // /api/books
                switch (method) {
                    case "GET" -> send(ex, 200, list(ex.getRequestURI().getQuery()));
                    case "POST" -> write(ex, nextId, 201);
                    default -> send(ex, 405, error(method + " not allowed here"));
                }
                return;
            }
            int id = Integer.parseInt(path.group(1));                      // /api/books/2
            if (!books.containsKey(id)) { send(ex, 404, error("book " + id + " not found")); return; }
            switch (method) {
                case "GET" -> send(ex, 200, books.get(id).json());
                case "PUT" -> write(ex, id, 200);
                case "DELETE" -> { books.remove(id); send(ex, 204, ""); }
                default -> send(ex, 405, error(method + " not allowed here"));
            }
        } catch (Exception e) {
            send(ex, 500, error("server error"));
        }
    }

    static String list(String query) {                                     // ?maxPrice=50000
        int max = query != null && query.startsWith("maxPrice=") ? Integer.parseInt(query.substring(9)) : Integer.MAX_VALUE;
        StringJoiner out = new StringJoiner(",", "[", "]");
        for (Book b : books.values()) if (b.price() <= max) out.add(b.json());
        return out.toString();
    }

    static void write(HttpExchange ex, int id, int status) throws Exception {
        String type = String.valueOf(ex.getRequestHeaders().getFirst("Content-Type"));
        if (!type.startsWith("application/json")) { send(ex, 415, error("send application/json")); return; }
        String body = new String(ex.getRequestBody().readAllBytes(), "UTF-8");
        Matcher title = Pattern.compile("\"title\"\\s*:\\s*\"([^\"]+)\"").matcher(body);
        Matcher price = Pattern.compile("\"price\"\\s*:\\s*(\\d+)").matcher(body);
        if (!title.find() || !price.find()) { send(ex, 400, error("title and price are required")); return; }
        if (status == 201) { nextId++; ex.getResponseHeaders().set("Location", "/api/books/" + id); }
        send(ex, status, save(id, title.group(1), Integer.parseInt(price.group(1))).json());
    }

    static String error(String message) { return "{\"error\":\"" + message + "\"}"; }

    static void send(HttpExchange ex, int status, String json) {
        try (ex) {
            byte[] body = json.getBytes("UTF-8");
            if (body.length > 0) ex.getResponseHeaders().set("Content-Type", "application/json");
            ex.sendResponseHeaders(status, body.length == 0 ? -1 : body.length);
            ex.getResponseBody().write(body);
        } catch (Exception ignored) { }
    }
}
```

</details>

Mở dòng lệnh ở thư mục đó, chạy và **để yên cửa sổ này**:

```console
$ java BookServer.java
Server ready at http://localhost:8080/api/books
```

Mở cửa sổ thứ hai để gửi yêu cầu. (Ứng dụng Spring Boot ở bài 1 đang chạy thì tắt đi, vì cả hai cùng dùng cổng 8080.)

File này dài hơn 90 dòng chỉ để làm vài việc đơn giản. Ở bài sau, cùng những việc đó, Spring Boot chỉ cần khoảng 30 dòng.

---

## 3. Mở phong bì ra xem

`curl` là lệnh gửi yêu cầu. Thêm `-v` để nó in ra **mọi thứ** được gửi đi và nhận về. Dấu `>` là gửi đi, dấu `<` là nhận về:

```console
$ curl -s -v localhost:8080/api/books/1 2>&1 | grep -E '^[<>{]' | grep -v 'bytes data'
> GET /api/books/1 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Wed, 23 Dec 2026 16:00:50 GMT
< Content-type: application/json
< Content-length: 58
<
{"id":1,"title":"Dế Mèn phiêu lưu ký","price":45000}
```

(Phần sau dấu `|` chỉ để lọc bớt cho gọn, gõ `curl -v localhost:8080/api/books/1` cũng được.)

**Phần gửi đi:**

| Dòng | Nghĩa |
| :--- | :--- |
| `GET /api/books/1 HTTP/1.1` | Muốn **lấy** thứ ở `/api/books/1` |
| `Host: localhost:8080` | Gửi cho máy nào |
| `User-Agent: curl/...` | Tôi là chương trình `curl` |
| `Accept: */*` | Trả về dạng nào tôi cũng nhận |

**Phần nhận về:**

| Dòng | Nghĩa |
| :--- | :--- |
| `HTTP/1.1 200 OK` | Mã trạng thái: thành công |
| `Content-type: application/json` | Nội dung là JSON |
| `Content-length: 58` | Dài 58 byte |
| `{"id":1,...}` | Nội dung chính, cách phần header một dòng trống |

Chỉ có vậy. HTTP là **chữ thường**, đọc được bằng mắt.

---

## 4. Năm phương thức

Phương thức nói lên bạn **muốn làm gì**. Năm phương thức hay dùng ứng với bốn việc cơ bản với dữ liệu:

![Bốn việc cơ bản: đọc là GET, thêm là POST, sửa là PUT hoặc PATCH, xóa là DELETE](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/02-methods.png)

| Phương thức | Việc | SQL tương ứng | Có body? |
| :--- | :--- | :--- | :---: |
| `GET` | Lấy về, **không thay đổi gì** | `SELECT` | Không |
| `POST` | Tạo mới | `INSERT` | Có |
| `PUT` | Thay **toàn bộ** một thứ đã có | `UPDATE` mọi cột | Có |
| `PATCH` | Sửa **một phần** | `UPDATE` vài cột | Có |
| `DELETE` | Xóa | `DELETE` | Thường không |

**Lấy tất cả**, rồi lấy một cuốn:

```console
$ curl -s localhost:8080/api/books
[{"id":1,"title":"Dế Mèn phiêu lưu ký","price":45000},{"id":2,"title":"Tắt đèn","price":38000},{"id":3,"title":"Số đỏ","price":62000}]
$ curl -s localhost:8080/api/books/2
{"id":2,"title":"Tắt đèn","price":38000}
```

**Thêm mới.** `-X POST` chọn phương thức, `-H` thêm header, `-d` là body, `-i` in kèm phần đầu của câu trả lời:

```console
$ curl -s -i -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Lão Hạc","price":30000}'
HTTP/1.1 201 Created
Date: Wed, 23 Dec 2026 16:00:50 GMT
Content-type: application/json
Content-length: 43
Location: /api/books/4

{"id":4,"title":"Lão Hạc","price":30000}
```

Mã **201** (*Created*), và header `Location` cho biết cuốn sách mới nằm ở đâu. Số `id` do **server** đặt, client không gửi.

**Sửa**, rồi **xóa**:

```console
$ curl -s -X PUT localhost:8080/api/books/4 -H "Content-Type: application/json" -d '{"title":"Lão Hạc","price":35000}'
{"id":4,"title":"Lão Hạc","price":35000}
$ curl -s -i -X DELETE localhost:8080/api/books/4
HTTP/1.1 204 No Content
Date: Wed, 23 Dec 2026 16:00:50 GMT
```

Mã **204** (*No Content*): đã xóa xong, và không có gì để gửi về.

> **Gõ địa chỉ trên trình duyệt luôn là GET.** Vì vậy không thể thử POST hay DELETE bằng thanh địa chỉ. Phải dùng `curl`, Postman, hoặc code JavaScript.

---

## 5. Mã trạng thái

### 5.1. Nhìn số đầu tiên

![Nhóm 2 là thành công, 3 là chuyển hướng, 4 là lỗi do người gửi, 5 là lỗi do server](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/02-status-codes.png)

| Nhóm | Nghĩa | Ai phải sửa? |
| :---: | :--- | :--- |
| **2**xx | Thành công | Không ai |
| **3**xx | Đi chỗ khác | Trình duyệt tự làm |
| **4**xx | Người gửi **gửi sai** | Client |
| **5**xx | Server **bị hỏng** | Lập trình viên backend, tức là bạn |

Chỉ cần phân biệt 4 và 5 là đã đỡ được nửa buổi tìm lỗi.

### 5.2. Tự tay tạo ra từng lỗi

(`-o /dev/null -w "%{http_code}\n"` nghĩa là bỏ nội dung, chỉ in mã trạng thái.)

```console
$ curl -s -i localhost:8080/api/books/99 | grep -E 'HTTP|error'
HTTP/1.1 404 Not Found
{"error":"book 99 not found"}
$ curl -s -i -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Sách quên ghi giá"}' | grep -E 'HTTP|error'
HTTP/1.1 400 Bad Request
{"error":"title and price are required"}
$ curl -s -i -X POST localhost:8080/api/books -d '{"title":"A","price":1000}' | grep -E 'HTTP|error'
HTTP/1.1 415 Unsupported Media Type
{"error":"send application/json"}
$ curl -s -i -X DELETE localhost:8080/api/books | grep -E 'HTTP|error'
HTTP/1.1 405 Method Not Allowed
{"error":"DELETE not allowed here"}
$ curl -s -i "localhost:8080/api/books?maxPrice=abc" | grep -E 'HTTP|error'
HTTP/1.1 500 Internal Server Error
{"error":"server error"}
```

| Mã | Tên | Trong ví dụ | Khi gặp trong Spring Boot |
| :---: | :--- | :--- | :--- |
| **404** | Not Found | Không có sách số 99 | Sai đường dẫn, hoặc không tìm thấy dữ liệu |
| **400** | Bad Request | Thiếu `price` | JSON sai, thiếu tham số, sai kiểu |
| **415** | Unsupported Media Type | Quên `Content-Type: application/json` | Trong Postman quên chọn **JSON** |
| **405** | Method Not Allowed | Không cho xóa cả danh sách | Có địa chỉ đó, nhưng không có phương thức đó |
| **500** | Internal Server Error | Server vấp khi đổi `abc` thành số | Code ném ngoại lệ. **Xem log của server** |

Khoan, dòng cuối có gì đó sai sai. Client gửi `maxPrice=abc` là lỗi của **client**, đáng lẽ phải là **400**. Server trả 500 vì người viết nó (là mình) đã quên kiểm tra. Đây là lỗi rất hay gặp trong dự án thật, và bạn sẽ sửa nó ở [bài tập 14.3](#143-khó-sửa-server-cho-tử-tế).

### 5.3. Những mã nên thuộc

| Mã | Khi nào trả về |
| :---: | :--- |
| 200 | Thành công, có dữ liệu trả về |
| 201 | Tạo mới thành công |
| 204 | Thành công, không có gì để trả về |
| 400 | Dữ liệu gửi lên không hợp lệ |
| 401 | Chưa đăng nhập |
| 403 | Đăng nhập rồi, nhưng **không có quyền** |
| 404 | Không tìm thấy |
| 409 | Bị trùng, ví dụ email đã có người dùng |
| 500 | Server gặp lỗi ngoài dự tính |

> **Mẹo phân biệt 401 và 403:** 401 là bảo vệ hỏi "anh là ai?". 403 là "tôi biết anh là ai, nhưng anh không được vào".

---

## 6. JSON

### 6.1. Sáu kiểu giá trị

JSON là cách viết dữ liệu bằng chữ. Đây là một cuốn sách có đủ mọi kiểu:

```json
{
  "id": 1,
  "title": "Dế Mèn phiêu lưu ký",
  "price": 45000,
  "inStock": true,
  "discount": null,
  "tags": ["thiếu nhi", "văn học"],
  "author": {
    "name": "Tô Hoài",
    "birthYear": 1920
  }
}
```

| Kiểu | Viết | Trong Java |
| :--- | :--- | :--- |
| Chuỗi | `"abc"`, luôn dùng **nháy kép** | `String` |
| Số | `45000`, `8.5`, không có nháy | `int`, `double`, `BigDecimal` |
| Đúng, sai | `true`, `false` | `boolean` |
| Không có gì | `null` | `null` |
| Mảng | `[ ... ]` | `List`, mảng |
| Object | `{ "tên": giá trị }` | Một object, hoặc `Map` |

![Object Book trong Java đổi thành JSON, mỗi thuộc tính thành một cặp tên và giá trị](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/02-java-json.png)

Đổi từ object Java sang JSON gọi là **serialize**, đổi ngược lại là **deserialize**. Spring Boot dùng thư viện **Jackson** để làm cả hai, bạn không phải viết gì.

### 6.2. Bốn lỗi viết JSON

| Sai | Đúng | Vì sao |
| :--- | :--- | :--- |
| `{'title': 'A'}` | `{"title": "A"}` | Phải dùng nháy kép |
| `{title: "A"}` | `{"title": "A"}` | Tên cũng phải có nháy |
| `{"a": 1, "b": 2,}` | `{"a": 1, "b": 2}` | Không có dấu phẩy sau phần tử cuối |
| `{"price": "45.000đ"}` | `{"price": 45000}` | Số thì viết số, không kèm chữ |

Gửi JSON sai, Spring Boot trả về **400**.

---

## 7. Đặt địa chỉ kiểu REST

### 7.1. REST là gì?

**REST** là một cách tổ chức API được dùng nhiều nhất. Ý chính rất đơn giản: **địa chỉ là danh từ, phương thức là động từ**.

![Địa chỉ /api/books là danh từ, ghép với GET, POST, PUT, DELETE thành các việc khác nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/02-rest.png)

| Việc | Đừng viết | Hãy viết |
| :--- | :--- | :--- |
| Lấy danh sách sách | `GET /getAllBooks` | `GET /api/books` |
| Lấy sách số 5 | `GET /getBook?id=5` | `GET /api/books/5` |
| Thêm sách | `POST /createBook` | `POST /api/books` |
| Sửa sách số 5 | `POST /updateBook/5` | `PUT /api/books/5` |
| Xóa sách số 5 | `GET /deleteBook/5` | `DELETE /api/books/5` |
| Lấy đánh giá của sách số 5 | `GET /bookReviews?book=5` | `GET /api/books/5/reviews` |

> [!CAUTION]
> `GET /deleteBook/5` không chỉ xấu mà còn **nguy hiểm**. Trình duyệt, công cụ tìm kiếm và phần mềm xem trước đường dẫn đều tự ý gọi GET, vì tin rằng GET không làm thay đổi gì.

### 7.2. Quy ước đặt tên

- Danh từ **số nhiều**: `/books`, không phải `/book`.
- Chữ thường, nối bằng gạch ngang: `/order-items`.
- Bắt đầu bằng `/api` để phân biệt với trang web thường.

### 7.3. Gửi thông tin ở đâu?

Có bốn chỗ để đặt thông tin, mỗi chỗ một việc:

| Chỗ | Ví dụ | Dùng cho | Trong Spring |
| :--- | :--- | :--- | :--- |
| Đường dẫn | `/api/books/5` | **Cái nào** | `@PathVariable` |
| Tham số | `?maxPrice=50000&page=2` | Lọc, sắp xếp, phân trang | `@RequestParam` |
| Body | `{"title": "..."}` | Dữ liệu để tạo, sửa | `@RequestBody` |
| Header | `Authorization: ...` | Thông tin đi kèm, như thẻ đăng nhập | `@RequestHeader` |

```console
$ curl -s "localhost:8080/api/books?maxPrice=50000"
[{"id":1,"title":"Dế Mèn phiêu lưu ký","price":45000},{"id":2,"title":"Tắt đèn","price":38000}]
```

(Địa chỉ có dấu `?` hoặc `&` thì nên đặt trong nháy kép, để dòng lệnh không hiểu nhầm.)

> Đừng để mật khẩu trong tham số. Địa chỉ bị lưu lại trong lịch sử trình duyệt và log của server.

---

## 8. Công cụ gửi yêu cầu

| Công cụ | Hợp với |
| :--- | :--- |
| Trình duyệt | Thử nhanh GET |
| **Postman** | Hằng ngày. Có giao diện, lưu lại được yêu cầu, chia sẻ cho nhóm |
| `curl` | Gõ nhanh, viết vào tài liệu, chạy trên máy chủ |
| Tab Network (`F12`) | Xem frontend đang gửi gì |

**Gửi POST bằng Postman**, từng bước:

1. Tải ở [postman.com](https://www.postman.com/downloads/), tạo yêu cầu mới.
2. Chọn phương thức **POST**, nhập `http://localhost:8080/api/books`.
3. Vào tab **Body**, chọn **raw**, rồi ở ô bên phải đổi **Text** thành **JSON**. Bước này hay bị quên nhất, và quên là gặp lỗi 415.
4. Dán `{"title": "Lão Hạc", "price": 30000}` rồi bấm **Send**.
5. Xem mã trạng thái ở góc phải phần trả lời, nội dung ở bên dưới.

---

## 9. Hai từ khó hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 9.1. Idempotent: làm nhiều lần vẫn như một lần

Mạng chập chờn, client không biết yêu cầu đã tới chưa nên gửi lại. Có sao không?

```console
$ curl -s -o /dev/null -w "%{http_code}\n" -X PUT localhost:8080/api/books/1 -H "Content-Type: application/json" -d '{"title":"Dế Mèn","price":50000}'
200
$ curl -s -o /dev/null -w "%{http_code}\n" -X PUT localhost:8080/api/books/1 -H "Content-Type: application/json" -d '{"title":"Dế Mèn","price":50000}'
200
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Chí Phèo","price":40000}'
{"id":5,"title":"Chí Phèo","price":40000}
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Chí Phèo","price":40000}'
{"id":6,"title":"Chí Phèo","price":40000}
```

`PUT` hai lần: sách số 1 vẫn là một cuốn giá 50000. `POST` hai lần: ra **hai** cuốn Chí Phèo với hai `id` khác nhau.

| | Không thay đổi dữ liệu (safe) | Gọi lại không sao (idempotent) |
| :--- | :---: | :---: |
| `GET` | Có | Có |
| `PUT` | Không | Có |
| `DELETE` | Không | Có |
| `POST` | Không | **Không** |
| `PATCH` | Không | Tùy cách viết |

Vì vậy thao tác như thanh toán, đặt hàng (thường là POST) phải có cách chống gửi trùng, như đã học ở [bài race condition](../../system-design/01-race-condition.md#71-unique-chặn-tạo-trùng).

### 9.2. Stateless: server không nhớ bạn là ai

Mỗi yêu cầu HTTP là một tờ phiếu **độc lập**. Server trả lời xong là quên. Câu "như lúc nãy" không có nghĩa gì với nó.

Vậy đăng nhập hoạt động thế nào? Sau khi đăng nhập đúng, server đưa cho client một **tấm thẻ** (token hoặc cookie). Từ đó mỗi yêu cầu client đều phải **kẹp thẻ theo** trong header. Server nhìn thẻ mà biết là ai.

---

## 10. Ví dụ tổng hợp: thiết kế API cho thư viện

Thư viện cần: quản lý sách, quản lý độc giả, cho mượn và trả sách. Hãy thiết kế địa chỉ **trước khi viết code**.

**Bước 1: tìm danh từ.** Sách (`books`), độc giả (`members`), lượt mượn (`loans`).

Để ý "mượn" nghe là động từ, nhưng một **lượt mượn** là danh từ: có người mượn, có sách, có ngày mượn, ngày trả. Biến hành động thành danh từ là mẹo quan trọng nhất khi thiết kế REST.

**Bước 2: ghép với phương thức.**

| Việc | Yêu cầu | Thành công | Lỗi có thể có |
| :--- | :--- | :---: | :--- |
| Tìm sách | `GET /api/books?keyword=mèn&page=1` | 200 | |
| Xem một cuốn | `GET /api/books/5` | 200 | 404 |
| Thêm sách | `POST /api/books` | 201 | 400 thiếu tên |
| Đăng ký độc giả | `POST /api/members` | 201 | 409 trùng email |
| Mượn sách | `POST /api/loans` | 201 | 404 không có sách, 409 đã có người mượn |
| Trả sách | `PATCH /api/loans/12` | 200 | 404 |
| Sách một độc giả đang mượn | `GET /api/members/3/loans?status=borrowed` | 200 | 404 |

**Bước 3: viết mẫu dữ liệu.** Yêu cầu mượn sách:

```json
{ "memberId": 3, "bookId": 5 }
```

Trả lời, mã 201:

```json
{ "id": 12, "memberId": 3, "bookId": 5, "borrowedAt": "2026-12-23", "status": "borrowed" }
```

Khi có lỗi, luôn trả về **cùng một dạng** để frontend dễ xử lý:

```json
{ "status": 409, "error": "Sách này đã có người mượn" }
```

Có bảng này, frontend và backend có thể **làm song song**: ai cũng biết phải gửi gì, nhận gì.

---

## 11. Đoán kết quả

### 11.1. Mã nào?

Chọn mã trạng thái phù hợp cho từng tình huống:

1. Đăng ký tài khoản, email đã có người dùng.
2. Người dùng thường bấm vào trang quản trị.
3. Database bị tắt khi đang lấy danh sách.
4. Xóa thành công một bình luận.

<details>
<summary><b>Xem đáp án</b></summary>

1. **409**: bị trùng. (Nhiều API dùng 400 cũng chấp nhận được.)
2. **403**: biết là ai, nhưng không có quyền.
3. **500**: lỗi phía server, người dùng không làm gì sai.
4. **204**: xong, không có gì để trả về.

</details>

### 11.2. Gửi nhầm chỗ

```bash
curl -X POST "localhost:8080/api/books?title=A&price=30000"
```

Server mẫu ở mục 2 sẽ trả về mã nào?

<details>
<summary><b>Xem đáp án</b></summary>

**415**. Dữ liệu nằm ở tham số, còn body thì trống và không có header `Content-Type: application/json`. Server kiểm tra header trước tiên nên từ chối ngay. Dữ liệu để tạo mới phải đặt trong body.

</details>

### 11.3. JSON này đúng chưa?

```json
{
  "name": "An",
  "scores": [8, 9.5, 7,],
  'class': "12A1"
}
```

<details>
<summary><b>Xem đáp án</b></summary>

Chưa, có **hai** lỗi: thừa dấu phẩy sau số 7, và `class` dùng nháy đơn. Dán vào một trang kiểm tra JSON hoặc vào IntelliJ là thấy ngay chỗ sai.

</details>

---

## 12. Lỗi thường gặp

| # | Lỗi | Cách đúng |
| :---: | :--- | :--- |
| 1 | Dùng GET để xóa hoặc sửa | Dùng DELETE, PUT, PATCH |
| 2 | Mọi thứ đều trả 200, lỗi ghi trong nội dung | Dùng đúng mã trạng thái, frontend dựa vào đó |
| 3 | Client gửi sai mà trả 500 | Kiểm tra dữ liệu và trả 400 |
| 4 | Đặt động từ trong địa chỉ | Danh từ số nhiều |
| 5 | Gặp 415 trong Postman | Chọn Body, raw, **JSON** |
| 6 | Gặp 405 | Địa chỉ đúng nhưng sai phương thức |
| 7 | Gặp 500 mà đi sửa bên client | Mở log server, tìm ngoại lệ |
| 8 | Viết JSON bằng nháy đơn | Nháy kép cho cả tên lẫn chuỗi |
| 9 | Gửi mật khẩu trong tham số trên địa chỉ | Đặt trong body, và dùng HTTPS |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - Web là **hỏi và đáp**: một request, một response.
> - Request gồm **phương thức, địa chỉ, header, body**. Response gồm **mã trạng thái, header, body**.
> - `GET` đọc, `POST` thêm, `PUT` thay toàn bộ, `PATCH` sửa một phần, `DELETE` xóa.
> - Mã **2xx** thành công, **4xx** người gửi sai, **5xx** server hỏng.
> - JSON dùng nháy kép, không có dấu phẩy thừa.
> - REST: địa chỉ là **danh từ số nhiều**, hành động nằm ở **phương thức**.
> - Đường dẫn để chỉ cái nào, tham số để lọc, body để gửi dữ liệu.

**Trả lời phỏng vấn trong 30 giây:** *"REST API tổ chức địa chỉ theo tài nguyên, là các danh từ như /books, còn hành động thể hiện qua phương thức HTTP: GET để đọc, POST để tạo, PUT để thay thế, PATCH để sửa một phần, DELETE để xóa. Server trả mã trạng thái phù hợp như 201 khi tạo mới, 400 khi dữ liệu sai, 404 khi không tìm thấy, 500 khi server lỗi. HTTP là stateless nên mỗi request phải mang đủ thông tin, kể cả token đăng nhập. GET, PUT, DELETE là idempotent, còn POST thì không."*

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** chạy `BookServer.java` rồi làm bằng cả `curl` lẫn Postman. Hỏng dữ liệu thì tắt server chạy lại, dữ liệu sẽ về như ban đầu.

### 14.1. Dễ: Dùng thử API

Với server mẫu, lần lượt: xem sách số 3, đổi giá sách đó thành 70000, xem lại, xóa nó, rồi xem lại lần nữa. Ghi mã trạng thái của **từng** bước.

<details>
<summary><b>Gợi ý</b></summary>

`PUT` thay toàn bộ, nên phải gửi đủ cả `title` lẫn `price`. Thêm `-i` để thấy mã trạng thái.

</details>

<details>
<summary><b>Lời giải</b></summary>

```console
$ curl -s -w " -> %{http_code}\n" localhost:8080/api/books/3
{"id":3,"title":"Số đỏ","price":62000} -> 200
$ curl -s -w " -> %{http_code}\n" -X PUT localhost:8080/api/books/3 -H "Content-Type: application/json" -d '{"title":"Số đỏ","price":70000}'
{"id":3,"title":"Số đỏ","price":70000} -> 200
$ curl -s -w " -> %{http_code}\n" localhost:8080/api/books/3
{"id":3,"title":"Số đỏ","price":70000} -> 200
$ curl -s -w " -> %{http_code}\n" -X DELETE localhost:8080/api/books/3
 -> 204
$ curl -s -w " -> %{http_code}\n" localhost:8080/api/books/3
{"error":"book 3 not found"} -> 404
```

Lần lượt: 200, 200, 200, 204, 404.

</details>

### 14.2. Vừa: Sửa một API viết ẩu

Viết lại các địa chỉ sau cho đúng kiểu REST, kèm mã trạng thái khi thành công:

```text
GET  /getStudents
POST /student/delete?id=7
GET  /addStudent?name=An&age=20
POST /student/changeEmail/7
GET  /getCoursesOfStudent?studentId=7
```

<details>
<summary><b>Gợi ý</b></summary>

Tìm danh từ trước: `students`, `courses`. Sửa **một phần** thông tin thì dùng phương thức nào?

</details>

<details>
<summary><b>Lời giải</b></summary>

| Cũ | Mới | Mã |
| :--- | :--- | :---: |
| `GET /getStudents` | `GET /api/students` | 200 |
| `POST /student/delete?id=7` | `DELETE /api/students/7` | 204 |
| `GET /addStudent?name=An&age=20` | `POST /api/students`, body `{"name":"An","age":20}` | 201 |
| `POST /student/changeEmail/7` | `PATCH /api/students/7`, body `{"email":"..."}` | 200 |
| `GET /getCoursesOfStudent?studentId=7` | `GET /api/students/7/courses` | 200 |

</details>

### 14.3. Khó: Sửa server cho tử tế

`GET /api/books?maxPrice=abc` đang trả **500**. Hãy sửa `BookServer.java` để trả **400** kèm lời nhắn `maxPrice must be a number`. Kiểm tra rằng `maxPrice=50000` vẫn chạy đúng.

<details>
<summary><b>Gợi ý</b></summary>

`Integer.parseInt("abc")` ném `NumberFormatException`. Trong phương thức `handle` đã có một khối `catch`. Bắt loại ngoại lệ này **trước** khối đó.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong phương thức `handle`, thêm một khối `catch` đứng trước `catch (Exception e)`:

```java
} catch (NumberFormatException e) {
    send(ex, 400, error("maxPrice must be a number"));
} catch (Exception e) {
    send(ex, 500, error("server error"));
}
```

```console
$ curl -s -w " -> %{http_code}\n" "localhost:8080/api/books?maxPrice=abc"
{"error":"maxPrice must be a number"} -> 400
$ curl -s -w " -> %{http_code}\n" "localhost:8080/api/books?maxPrice=40000"
[{"id":2,"title":"Tắt đèn","price":38000}] -> 200
```

Khối cụ thể phải đứng trước khối tổng quát, đúng như đã học về ngoại lệ trong Java. Với Spring Boot, chuyện này được làm sẵn: khai báo `@RequestParam Integer maxPrice` là gửi `abc` sẽ tự nhận 400.

</details>

---

## 15. Câu hỏi ôn tập

### Hỏi và đáp

<details>
<summary><b>Câu 1:</b> HTTP request gồm những phần nào?</summary>

Phương thức, địa chỉ, header, và body (nếu có). GET và DELETE thường không có body. POST, PUT, PATCH thường mang body là JSON.

</details>

<details>
<summary><b>Câu 2:</b> HTTP response gồm những phần nào?</summary>

Mã trạng thái, header, và body (nếu có). Ví dụ `200 OK`, header `Content-Type: application/json`, body là danh sách sách. Mã 204 thì không có body.

</details>

<details>
<summary><b>Câu 3:</b> Server có tự gửi dữ liệu khi chưa được hỏi không?</summary>

Không. Trong HTTP thông thường, server chỉ trả lời khi có yêu cầu.

</details>

<details>
<summary><b>Câu 4:</b> Trong <code>http://localhost:8080/api/books?maxPrice=50000</code>, đâu là đường dẫn, đâu là tham số?</summary>

`/api/books` là đường dẫn, `maxPrice=50000` là tham số. Còn `localhost` là máy cần tới, `8080` là cổng. Có nhiều tham số thì nối bằng dấu `&`.

</details>

<details>
<summary><b>Câu 5:</b> Header khác body ở điểm nào?</summary>

Header là thông tin đi kèm, như kiểu nội dung. Body là nội dung chính.

</details>

### Phương thức

<details>
<summary><b>Câu 6:</b> Kể năm phương thức hay dùng và việc của chúng.</summary>

GET đọc, POST tạo mới, PUT thay toàn bộ, PATCH sửa một phần, DELETE xóa.

</details>

<details>
<summary><b>Câu 7:</b> Gõ địa chỉ trên trình duyệt là gửi phương thức nào?</summary>

GET. Vì vậy không thử được POST hay DELETE bằng thanh địa chỉ, phải dùng Postman, `curl` hoặc file `.http` trong IntelliJ.

</details>

<details>
<summary><b>Câu 8:</b> PUT và PATCH khác nhau thế nào?</summary>

PUT gửi toàn bộ dữ liệu để thay thế. PATCH chỉ gửi phần cần sửa.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không được dùng GET để xóa dữ liệu?</summary>

Trình duyệt và nhiều công cụ tự gọi GET vì tin rằng nó không thay đổi gì, nên dữ liệu có thể bị xóa ngoài ý muốn.

</details>

<details>
<summary><b>Câu 10:</b> Idempotent nghĩa là gì?</summary>

Gọi một lần hay nhiều lần thì kết quả trên server vẫn như nhau.

</details>

<details>
<summary><b>Câu 11:</b> Phương thức nào không idempotent?</summary>

POST. Gọi hai lần thường tạo ra hai bản ghi. PATCH thì tùy cách viết.

</details>

### Mã trạng thái

<details>
<summary><b>Câu 12:</b> Mã nhóm 4xx và 5xx khác nhau thế nào?</summary>

4xx là người gửi gửi sai. 5xx là server gặp lỗi. Mẹo nhớ để biết ai phải sửa: 4xx thì xem lại yêu cầu mình gửi, 5xx thì người viết server mở log ra xem.

</details>

<details>
<summary><b>Câu 13:</b> Tạo mới thành công nên trả mã nào?</summary>

201 Created. Thường kèm header `Location` chỉ tới địa chỉ của thứ vừa tạo, ví dụ `/api/books/7`.

</details>

<details>
<summary><b>Câu 14:</b> Xóa thành công mà không có gì để trả về thì dùng mã nào?</summary>

204 No Content. Trả 200 kèm một lời nhắn cũng được. Điều quan trọng là cả dự án làm thống nhất một kiểu.

</details>

<details>
<summary><b>Câu 15:</b> Mã 400 nghĩa là gì?</summary>

Yêu cầu không hợp lệ: thiếu dữ liệu, sai kiểu, hoặc JSON viết sai.

</details>

<details>
<summary><b>Câu 16:</b> 401 và 403 khác nhau thế nào?</summary>

401 là chưa đăng nhập. 403 là đã đăng nhập nhưng không có quyền.

</details>

<details>
<summary><b>Câu 17:</b> 404 và 405 khác nhau thế nào?</summary>

404 là không có địa chỉ hoặc dữ liệu đó. 405 là có địa chỉ nhưng không hỗ trợ phương thức đó.

</details>

<details>
<summary><b>Câu 18:</b> Gặp 415 khi gửi POST bằng Postman thì sửa thế nào?</summary>

Vào Body, chọn raw và đổi kiểu thành JSON để có header `Content-Type: application/json`.

</details>

<details>
<summary><b>Câu 19:</b> Gặp mã 500 thì xem ở đâu trước tiên?</summary>

Xem log của server để tìm ngoại lệ. Client chỉ thấy một câu chung chung, còn nguyên nhân thật nằm trong stack trace. Tìm dòng đầu tiên có tên file của mình.

</details>

<details>
<summary><b>Câu 20:</b> Email đăng ký bị trùng thì nên trả mã nào?</summary>

409 Conflict. Dữ liệu đúng dạng, chỉ là đụng với thứ đã có. Nhiều nơi cũng dùng 400, miễn là có lời nhắn rõ ràng.

</details>

### JSON

<details>
<summary><b>Câu 21:</b> JSON là gì?</summary>

Là cách viết dữ liệu bằng chữ theo cặp tên và giá trị, ngôn ngữ nào cũng đọc được.

</details>

<details>
<summary><b>Câu 22:</b> Kể các kiểu giá trị trong JSON.</summary>

Chuỗi, số, đúng sai, null, mảng và object. Không có kiểu ngày giờ, nên ngày được viết thành chuỗi, ví dụ `"2026-12-25"`.

</details>

<details>
<summary><b>Câu 23:</b> Tìm lỗi trong <code>{'name': "An", "age": 20,}</code>.</summary>

Dùng nháy đơn cho `name`, và thừa dấu phẩy ở cuối. Viết đúng là `{"name": "An", "age": 20}`. JSON cũng không cho viết chú thích.

</details>

<details>
<summary><b>Câu 24:</b> Serialize và deserialize nghĩa là gì?</summary>

Serialize là đổi object thành JSON. Deserialize là đổi JSON thành object.

</details>

<details>
<summary><b>Câu 25:</b> Thư viện nào làm việc chuyển đổi JSON trong Spring Boot?</summary>

Jackson. Nó có sẵn trong starter làm web, bạn không phải gọi trực tiếp: chỉ cần trả về object là xong.

</details>

### REST

<details>
<summary><b>Câu 26:</b> Nguyên tắc chính khi đặt địa chỉ REST là gì?</summary>

Địa chỉ là danh từ số nhiều, hành động thể hiện bằng phương thức HTTP.

</details>

<details>
<summary><b>Câu 27:</b> Viết lại <code>GET /deleteBook/5</code> cho đúng.</summary>

`DELETE /api/books/5`. Hành động "xóa" đã nằm ở chữ `DELETE`, nên địa chỉ chỉ còn nói đang làm với thứ gì.

</details>

<details>
<summary><b>Câu 28:</b> Khi nào dùng đường dẫn, khi nào dùng tham số?</summary>

Đường dẫn để chỉ một thứ cụ thể, tham số để lọc, sắp xếp, phân trang.

</details>

<details>
<summary><b>Câu 29:</b> Lấy các đánh giá của sách số 5 thì đặt địa chỉ thế nào?</summary>

`GET /api/books/5/reviews`. Đọc từ trái sang: trong các sách, lấy cuốn số 5, rồi lấy các đánh giá của nó. Lồng quá hai tầng thì nên tách ra cho dễ dùng.

</details>

<details>
<summary><b>Câu 30:</b> HTTP là stateless nghĩa là gì, vậy đăng nhập làm sao?</summary>

Server không nhớ các yêu cầu trước. Sau khi đăng nhập, client phải gửi kèm token hoặc cookie trong mỗi yêu cầu.

</details>

---

| [« Bài 1: Làm quen với Spring Boot](./01-overview.md) | [Về đầu trang](#bài-2-web-nói-chuyện-với-nhau-thế-nào-http-rest-and-json) | [Bài 3: IoC, DI và Bean »](./03-ioc-and-di.md) |
| :--- | :---: | ---: |
