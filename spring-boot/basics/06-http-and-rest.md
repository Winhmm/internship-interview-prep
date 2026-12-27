# Bài 6: HTTP, REST và JSON (HTTP and REST)

> **Spring Boot · Căn bản · Bài 6/20**
>
> Từ bài này ta bắt đầu làm web thật sự. Nhưng trước khi viết thêm controller, phải hiểu trình duyệt và máy chủ **nói với nhau bằng thứ tiếng gì**. Thứ tiếng đó là HTTP, và nó đơn giản tới mức bạn có thể tự viết một máy chủ hiểu nó trong ba mươi dòng. Hiểu xong HTTP, ta thiết kế toàn bộ API cho cửa hàng trên giấy, để những bài sau chỉ việc xây theo.

**Sau bài này bạn sẽ nắm được:**

- [x] Đọc được một request và một response ở dạng thô
- [x] Dùng đúng GET, POST, PUT, PATCH, DELETE và hiểu vì sao phân biệt chúng
- [x] Chọn đúng mã trạng thái: 200, 201, 204, 400, 401, 403, 404, 409, 500
- [x] Viết JSON đúng cú pháp, biết nó ứng với kiểu nào trong Java
- [x] Đặt đường dẫn theo kiểu REST
- [x] Gửi thử request bằng Postman, đọc được tab Network của trình duyệt

**Bản đồ bài học:**

```mermaid
mindmap
  root((HTTP và REST))
    HTTP là chữ
      Request
      Response
      Tự viết máy chủ
    Phương thức
      GET
      POST
      PUT và PATCH
      DELETE
    Mã trạng thái
      2xx ổn
      4xx lỗi khách
      5xx lỗi máy chủ
    JSON
      Object và mảng
    REST
      Đường dẫn là danh từ
    Công cụ
      Postman
      Tab Network
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở tab **Network** của trình duyệt rồi vào một trang bán hàng quen thuộc. Bấm lung tung và nhìn request chạy. Mười phút như vậy bằng một giờ đọc.
> 2. Khi dạy, cho hai học viên viết request và response **ra giấy** rồi chuyền cho nhau. Người nhận chỉ được làm đúng theo chữ trên giấy.
> 3. Đừng học thuộc bốn mươi mã trạng thái. Nhớ chín mã trong bài là đủ cho nhiều năm.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 5](./05-auto-configuration.md). Mục 1 có dùng socket, đã đọc [bài socket](../../java-core/networking/01-sockets.md) thì tốt, chưa đọc vẫn theo được.
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [HTTP chỉ là chữ](#1-http-chỉ-là-chữ)
2. [Nhìn project của mình bằng con mắt mới](#2-nhìn-project-của-mình-bằng-con-mắt-mới)
3. [Method: muốn làm gì?](#3-method-muốn-làm-gì)
4. [Status code: kết quả ra sao?](#4-status-code-kết-quả-ra-sao)
5. [JSON: dữ liệu viết bằng chữ](#5-json-dữ-liệu-viết-bằng-chữ)
6. [REST: đặt đường dẫn sao cho đoán được](#6-rest-đặt-đường-dẫn-sao-cho-đoán-được)
7. [Thực hành: thiết kế API cho shop](#7-thực-hành-thiết-kế-api-cho-shop)
8. [Phía sau: ai đọc những dòng chữ đó?](#8-phía-sau-ai-đọc-những-dòng-chữ-đó)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An nhận đặt hàng **qua thư**. Lúc đầu khách viết sao cũng được, và An mất cả buổi để đoán ý. Vậy nên An in sẵn mẫu thư, ai muốn đặt thì điền theo:

```text
VIỆC:      XEM GIÁ
MÓN:       bàn phím số 1
NGÔN NGỮ:  tiếng Việt
----------------------
(nội dung thêm, nếu có)
```

An cũng trả lời theo mẫu:

```text
KẾT QUẢ:   200, ỔN
DẠNG:      văn bản
----------------------
Bàn phím cơ, 890.000 đồng
```

Có mẫu chung, ai viết ai đọc cũng hiểu. Khách không cần biết An sắp xếp kho thế nào. An không cần biết khách ngồi ở đâu.

![Mẫu thư đặt hàng và mẫu thư trả lời, mỗi mẫu có dòng đầu, các dòng thông tin và phần nội dung](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-06-story.png)

**HTTP chính là cái mẫu thư đó.** Không hơn.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **HTTP** | Quy ước viết request và response | Mẫu thư |
| **Method (phương thức HTTP)** | Muốn làm gì: xem, thêm, sửa, xóa | Dòng "VIỆC" |
| **Header** | Thông tin kèm theo, dạng `Tên: giá trị` | Các dòng ghi chú trên phong bì |
| **Body (thân)** | Nội dung chính | Ruột thư |
| **Status code** | Con số cho biết kết quả | Dòng "KẾT QUẢ" |
| **JSON** | Cách viết dữ liệu bằng chữ mà ngôn ngữ nào cũng đọc được | Biểu mẫu điền sẵn |
| **REST** | Cách đặt tên đường dẫn và dùng method cho thống nhất | Quy tắc đặt mã hàng |
| **Idempotent (lặp lại không sao)** | Gửi một lần hay mười lần, kết quả cuối như nhau | Bấm nút gọi thang máy nhiều lần |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Vài địa chỉ GET đơn giản |
| **Sau bài này** | Chưa thêm code, nhưng có **bản thiết kế API** đầy đủ và bộ công cụ để thử |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 7 | Đọc được request, response, dùng Postman |
| **Lần hai** | 5, 6, 8 | Viết JSON đúng, thiết kế được API cho shop |
| **Khi ôn phỏng vấn** | 9, 10, 11 | Trả lời PUT khác PATCH, 401 khác 403, POST có idempotent không |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành).

---

## 1. HTTP chỉ là chữ

### 1.1. Tự viết một máy chủ hiểu HTTP

Ở bài 1 ta dùng `HttpServer` có sẵn của Java. Lần này xuống thấp hơn nữa: dùng **socket**, tức là một đường ống chuyển chữ qua mạng. Máy chủ dưới đây in ra **nguyên văn** những gì nhận được, rồi tự tay viết câu trả lời:

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.io.OutputStream;
import java.net.ServerSocket;
import java.net.Socket;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.charset.StandardCharsets;

public class Main {
    static void serveOne(ServerSocket server) throws Exception {
        try (Socket socket = server.accept()) {                                    // chờ một khách
            var in = new BufferedReader(new InputStreamReader(socket.getInputStream(), StandardCharsets.UTF_8));
            System.out.println("----- the server received:");
            String line;
            while ((line = in.readLine()) != null && !line.isEmpty()) {            // đọc tới dòng trống
                System.out.println(line);
            }
            String body = "{\"message\":\"xin chào\"}";
            String response = "HTTP/1.1 200 OK\r\n"                                // dòng trạng thái
                    + "Content-Type: application/json\r\n"                         // header
                    + "Content-Length: " + body.getBytes(StandardCharsets.UTF_8).length + "\r\n"
                    + "\r\n"                                                       // dòng trống: hết header
                    + body;                                                        // thân
            OutputStream out = socket.getOutputStream();
            out.write(response.getBytes(StandardCharsets.UTF_8));
            out.flush();
        }
    }

    public static void main(String[] args) throws Exception {
        try (ServerSocket server = new ServerSocket(8082)) {
            Thread worker = new Thread(() -> {
                try {
                    serveOne(server);
                } catch (Exception e) {
                    e.printStackTrace();
                }
            });
            worker.start();
            HttpClient client = HttpClient.newBuilder().version(HttpClient.Version.HTTP_1_1).build();
            HttpRequest request = HttpRequest.newBuilder(URI.create("http://localhost:8082/hello?name=An"))
                    .header("Accept", "application/json").build();
            HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
            worker.join();
            System.out.println("----- the client understood:");
            System.out.println(response.statusCode() + " | " + response.headers().firstValue("Content-Type").orElse("") + " | " + response.body());
        }
    }
}
```

**Kết quả:**

```text
----- the server received:
GET /hello?name=An HTTP/1.1
Host: localhost:8082
User-Agent: Java-http-client/21.0.13.1
Accept: application/json
----- the client understood:
200 | application/json | {"message":"xin chào"}
```

Chỉ là **những dòng chữ**. Tomcat làm đúng việc này, có điều nó chịu được hàng nghìn khách cùng lúc và xử lý đủ mọi trường hợp oái oăm.

### 1.2. Mổ xẻ request

```text
GET /hello?name=An HTTP/1.1        ← dòng đầu: METHOD, đường dẫn, phiên bản
Host: localhost:8082               ← header: gửi tới đâu
Accept: application/json           ← header: tôi muốn nhận dạng JSON
                                   ← một dòng TRỐNG: hết header
(thân, nếu có)                     ← GET thường không có thân
```

### 1.3. Mổ xẻ response

```text
HTTP/1.1 200 OK                    ← dòng trạng thái: phiên bản, mã, tên của mã
Content-Type: application/json     ← thân viết dạng gì
Content-Length: 23                 ← thân dài bao nhiêu byte
                                   ← dòng trống
{"message":"xin chào"}             ← thân
```

Hai mẫu giống nhau: **một dòng đầu, các header, một dòng trống, rồi thân**. Nhớ được chừng đó là đọc được mọi request trên đời.

---

## 2. Nhìn project của mình bằng con mắt mới

### 2.1. Bằng dòng lệnh

Bật project `shop` lên. `curl` có sẵn trên Windows 10 trở lên (trong PowerShell gõ `curl.exe`), tùy chọn `-v` để hiện cả phần thô:

```console
$ curl -v http://localhost:8080/api/info
> GET /api/info HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200
< Content-Type: application/json
< Content-Length: 85
< Date: Sun, 27 Dec 2026 18:56:52 GMT
<
{"name":"An Shop","slogan":"Bàn phím, chuột, tai nghe","freeShippingFrom":500000}
```

Dòng có dấu `>` là gửi đi, dấu `<` là nhận về. Đúng y mẫu ở mục 1. (Tomcat chỉ gửi con số `200`, bỏ chữ `OK` cho gọn. Máy chỉ cần con số.)

### 2.2. Bằng trình duyệt

Mở **http://localhost:8080/api/info**, bấm `F12`, chọn tab **Network**, tải lại trang. Bấm vào dòng `info` hiện ra: phần **Headers** cho thấy request và response, phần **Response** cho thấy thân.

Từ giờ, mỗi khi giao diện "không chạy", việc đầu tiên là mở tab này. Nó trả lời ngay câu hỏi quan trọng nhất: *request có được gửi đi không, và máy chủ trả lời gì?*

### 2.3. Bằng Postman

Trình duyệt gõ địa chỉ thì chỉ gửi được `GET`. Để thử `POST`, `PUT`, `DELETE`, ta cần công cụ:

1. Tải [Postman](https://www.postman.com/downloads/), cài và mở lên.
2. Bấm dấu `+` để mở một tab request mới.
3. Chọn method ở ô bên trái, dán địa chỉ vào ô bên cạnh, bấm **Send**.
4. Khi cần gửi JSON: tab **Body**, chọn **raw**, ô bên phải chọn **JSON**, rồi dán nội dung vào.
5. Khi cần header: tab **Headers**, điền tên và giá trị.

Trong khóa này, mọi request được viết dạng thô như sau. Bạn chuyển từng phần vào đúng ô của Postman:

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "Bàn phím cơ", "price": 890000 }
```

Chọn `POST`, dán địa chỉ, dán phần dưới dòng trống vào Body dạng JSON. Header `Content-Type` thì Postman tự thêm khi bạn chọn JSON.

---

## 3. Method: muốn làm gì?

### 3.1. Năm method

| Method | Ý nghĩa | Ví dụ ở shop | Có thân không? |
| :--- | :--- | :--- | :---: |
| **GET** | Lấy về xem | Xem danh sách sản phẩm | Không |
| **POST** | Tạo cái mới | Thêm sản phẩm, đặt hàng | Có |
| **PUT** | Thay **toàn bộ** cái đang có | Sửa sản phẩm, gửi đủ mọi trường | Có |
| **PATCH** | Sửa **một phần** | Đổi trạng thái đơn | Có |
| **DELETE** | Xóa | Xóa sản phẩm | Không |

### 3.2. Vì sao phải phân biệt, cái nào mà chẳng chạy?

Đúng là bạn có thể viết `GET /delete-product?id=5` và nó sẽ xóa thật. Nhưng cả thế giới web đã thống nhất vài lời hứa, và nhiều phần mềm đứng giữa đường **tin** vào những lời hứa đó:

**Lời hứa 1: GET không làm thay đổi gì** (gọi là *an toàn*). Vì vậy trình duyệt tự tải trước các liên kết, Google tự bấm vào mọi link nó thấy, máy chủ trung gian tự lưu lại kết quả. Có một chuyện thật hay được kể lại: công cụ tăng tốc duyệt web tự bấm trước mọi liên kết trên trang quản trị, và xóa sạch dữ liệu của người ta, vì nút xóa được làm bằng GET.

**Lời hứa 2: gửi lại không sao** (gọi là *idempotent*). Mạng chập chờn, trình duyệt không biết request đã tới chưa, có nên gửi lại không?

| Method | An toàn | Gửi lại không sao | Vì sao |
| :--- | :---: | :---: | :--- |
| GET | Có | Có | Xem mười lần vẫn thế |
| PUT | Không | Có | "Đặt giá thành 100" mười lần thì giá vẫn 100 |
| DELETE | Không | Có | Xóa rồi thì xóa nữa vẫn là đã xóa |
| PATCH | Không | Tùy | "Đặt thành 100" thì được, "tăng thêm 10" thì không |
| POST | Không | **Không** | "Tạo đơn hàng" mười lần là mười đơn |

Đó là lý do trình duyệt hỏi *"Bạn có muốn gửi lại biểu mẫu không?"* khi bạn tải lại trang vừa gửi POST. Và là lý do nút "Đặt hàng" phải khóa lại sau khi bấm.

---

## 4. Status code: kết quả ra sao?

### 4.1. Nhìn chữ số đầu

| Nhóm | Nghĩa | Lỗi của ai? |
| :---: | :--- | :--- |
| **2xx** | Ổn | |
| **3xx** | Đi chỗ khác mà tìm | |
| **4xx** | Request có vấn đề | **Khách**, gửi lại y hệt vẫn hỏng |
| **5xx** | Máy chủ hỏng | **Chúng ta**, phải sửa code |

### 4.2. Chín mã cần thuộc

| Mã | Tên | Dùng khi |
| :---: | :--- | :--- |
| **200** | OK | Xem, sửa thành công |
| **201** | Created | Tạo mới thành công |
| **204** | No Content | Thành công và không có gì để trả về, thường sau khi xóa |
| **400** | Bad Request | Dữ liệu gửi lên sai: thiếu trường, sai kiểu, giá âm |
| **401** | Unauthorized | **Chưa đăng nhập**. Tôi chưa biết bạn là ai |
| **403** | Forbidden | **Không có quyền**. Tôi biết bạn là ai, và bạn không được làm việc này |
| **404** | Not Found | Không có thứ này |
| **409** | Conflict | Chọi với trạng thái hiện tại: hết hàng, email đã có người dùng |
| **500** | Internal Server Error | Code của chúng ta ném lỗi mà không ai xử lý |

### 4.3. Xem Spring Boot trả mã gì khi chưa làm gì cả

Gọi địa chỉ không có:

```http
GET http://localhost:8080/api/xyz
```

**Trả về `404 Not Found`:**

```json
{"timestamp": "2026-12-27T18:56:52.695Z", "status": 404, "error": "Not Found", "path": "/api/xyz"}
```

Đúng địa chỉ nhưng sai method:

```http
POST http://localhost:8080/api/info
```

**Trả về `405 Method Not Allowed`:**

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET

{"timestamp": "2026-12-27T18:56:52.709Z", "status": 405, "error": "Method Not Allowed", "path": "/api/info"}
```

Để ý header `Allow`: máy chủ còn nói cho biết địa chỉ này nhận method nào.

Thiếu tham số bắt buộc, rồi sai kiểu:

```http
GET http://localhost:8080/api/shipping/fee
```

**Trả về `400 Bad Request`:**

```json
{"timestamp": "2026-12-27T18:56:52.723Z", "status": 400, "error": "Bad Request", "path": "/api/shipping/fee"}
```

```http
GET http://localhost:8080/api/shipping/fee?subtotal=abc
```

**Trả về `400 Bad Request`:**

```json
{"timestamp": "2026-12-27T18:56:52.734Z", "status": 400, "error": "Bad Request", "path": "/api/shipping/fee"}
```

Bạn chưa viết dòng nào kiểm tra, mà đã có bốn câu trả lời đúng mã. Spring MVC lo sẵn những lỗi thuộc về **hình thức**. Lỗi thuộc về **nghiệp vụ** (giá âm, hết hàng) thì ta phải tự nói, ở bài 12.

> [!CAUTION]
> Đừng bao giờ trả `200 OK` kèm `{"error": "hết hàng"}`. Bên nhận nhìn mã trước, thấy 200 là coi như xong. Mã trạng thái phải nói thật.

---

## 5. JSON: dữ liệu viết bằng chữ

### 5.1. Cú pháp

```json
{
  "id": 1,
  "name": "Bàn phím cơ",
  "price": 890000,
  "inStock": true,
  "discount": null,
  "tags": ["có dây", "đèn nền"],
  "category": { "id": 2, "name": "Bàn phím" }
}
```

| JSON | Java |
| :--- | :--- |
| `{ }` object | Class hoặc record |
| `[ ]` mảng | `List` |
| `"chữ"` | `String` (hoặc `LocalDate`, enum, viết dưới dạng chữ) |
| `123`, `1.5` | `int`, `long`, `double`, `BigDecimal` |
| `true`, `false` | `boolean` |
| `null` | `null` |

### 5.2. Luật dễ quên

- Tên trường **bắt buộc** nằm trong ngoặc kép, không phải ngoặc đơn.
- **Không** có dấu phẩy sau phần tử cuối.
- **Không** có ghi chú.
- JSON không có kiểu ngày tháng. Quy ước chung là chữ theo chuẩn ISO: `"2026-12-28T09:30:00"`.

---

## 6. REST: đặt đường dẫn sao cho đoán được

### 6.1. Ý tưởng

**REST** là một phong cách thiết kế, với ý chính: *mọi thứ là **tài nguyên**, mỗi tài nguyên có một địa chỉ, và dùng method của HTTP để nói muốn làm gì với nó.*

So hai người thiết kế cho cùng cửa hàng:

| Việc | Người thứ nhất | Người thứ hai (REST) |
| :--- | :--- | :--- |
| Xem danh sách | `GET /getAllProducts` | `GET /products` |
| Xem một cái | `GET /product/detail?id=1` | `GET /products/1` |
| Thêm | `POST /createProduct` | `POST /products` |
| Sửa | `POST /product/update/1` | `PUT /products/1` |
| Xóa | `GET /deleteProduct?id=1` | `DELETE /products/1` |

Người thứ nhất phải tra tài liệu cho **từng** việc. Với người thứ hai, biết cách làm với `products` là **đoán** được cách làm với `categories`, `orders`.

### 6.2. Năm quy tắc

1. **Đường dẫn là danh từ, số nhiều.** Động từ đã nằm ở method. `/products`, không phải `/getProducts`.
2. **Cái cụ thể thì thêm mã vào sau:** `/products/1`.
3. **Thuộc về nhau thì lồng một cấp:** `/categories/2/products`. Đừng lồng quá hai cấp.
4. **Lọc, sắp xếp, phân trang thì dùng tham số sau dấu `?`:** `/products?category=2&sort=price`.
5. **Chữ thường, nối bằng gạch ngang:** `/order-items`, không phải `/orderItems`.

Đường dẫn hay tham số? Hỏi: *bỏ nó đi thì câu hỏi còn nghĩa không?* `/products/1` bỏ số `1` thì thành câu hỏi khác hẳn, vậy nó thuộc đường dẫn. `/products?sort=price` bỏ phần sau thì vẫn là danh sách sản phẩm, vậy nó là tham số.

### 6.3. HTTP không có trí nhớ

Mỗi request là một lá thư **độc lập**. Máy chủ xử lý xong là quên. Request thứ hai không biết gì về request thứ nhất, dù cùng một người gửi.

![Hai request của cùng một khách, máy chủ không nhớ gì giữa hai lần nên lần nào cũng phải kèm token](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-06-stateless.png)

Nhờ vậy mà dễ phục vụ nhiều khách: có mười máy chủ thì request nào vào máy nào cũng được. Cái giá: muốn được nhận ra, khách phải **tự xưng tên mỗi lần**, bằng một mẩu thông tin gửi kèm trong header. Đó là chuyện của bài 16.

---

## 7. Thực hành: thiết kế API cho shop

Trước khi viết code, viết ra giấy. Ta đã có danh sách việc ở [bài 1](./01-overview.md#6-project-sẽ-xây-cửa-hàng-của-an). Đi từng dòng và hỏi: tài nguyên là gì, method nào, ai được gọi, trả mã gì.

### 7.1. Sản phẩm và danh mục

| Method và đường dẫn | Việc | Ai | Thành công | Có thể lỗi |
| :--- | :--- | :--- | :---: | :--- |
| `GET /api/products` | Danh sách, có tìm và lọc | Mọi người | 200 | 400 |
| `GET /api/products/{id}` | Xem một sản phẩm | Mọi người | 200 | 404 |
| `POST /api/products` | Thêm | Quản lý | 201 | 400, 401, 403 |
| `PUT /api/products/{id}` | Sửa toàn bộ | Quản lý | 200 | 400, 404 |
| `DELETE /api/products/{id}` | Xóa | Quản lý | 204 | 404 |
| `GET /api/categories` | Danh sách danh mục | Mọi người | 200 | |

### 7.2. Tài khoản

| Method và đường dẫn | Việc | Ai | Thành công | Có thể lỗi |
| :--- | :--- | :--- | :---: | :--- |
| `POST /api/auth/register` | Đăng ký | Mọi người | 201 | 400, 409 |
| `POST /api/auth/login` | Đăng nhập, nhận token | Mọi người | 200 | 401 |

Đăng nhập là **tạo một phiên**, nên dùng POST. Hơn nữa mật khẩu nằm trong thân, không bị ghi vào lịch sử trình duyệt như khi nằm trên đường dẫn.

### 7.3. Đơn hàng

| Method và đường dẫn | Việc | Ai | Thành công | Có thể lỗi |
| :--- | :--- | :--- | :---: | :--- |
| `POST /api/orders` | Đặt hàng | Khách đã đăng nhập | 201 | 400, 401, 409 hết hàng |
| `GET /api/orders` | Đơn của tôi | Khách đã đăng nhập | 200 | 401 |
| `GET /api/orders/{id}` | Xem một đơn | Chủ đơn, quản lý | 200 | 404 |
| `POST /api/orders/{id}/cancel` | Hủy đơn | Chủ đơn | 200 | 409 đã giao |
| `PATCH /api/orders/{id}/status` | Đổi trạng thái | Quản lý | 200 | 409 |
| `GET /api/reports/revenue` | Doanh thu | Quản lý | 200 | 403 |

Hai chỗ đáng bàn:

- **`/cancel` là động từ, sao lại có trong đường dẫn?** Hủy đơn không chỉ là đổi một cột. Nó trả hàng về kho, có thể hoàn tiền. Khi một hành động không khớp với "tạo, sửa, xóa", người ta chấp nhận một động từ ở cuối, dùng `POST`. Quy tắc là để giúp mình, không phải để tôn thờ.
- **Khách xem đơn của người khác thì trả 403 hay 404?** Ta sẽ trả **404**. Trả 403 là vô tình xác nhận "đơn số 57 có tồn tại", và người tò mò có thể dò ra shop bán được bao nhiêu đơn.

In bảng này ra hoặc để cạnh màn hình. Từ bài 7 tới bài 16, ta lần lượt biến từng dòng thành code.

### 7.4. Lưu bộ request trong Postman

Tạo một **Collection** tên `Shop`, mỗi bài học thêm request vào đó. Lưu địa chỉ gốc thành biến: trong Collection, tab **Variables**, thêm `baseUrl` với giá trị `http://localhost:8080`, rồi dùng `{{baseUrl}}/api/products`. Sau này đưa lên máy chủ, chỉ cần đổi một chỗ.

---

## 8. Phía sau: ai đọc những dòng chữ đó?

Quay lại project `shop` và ráp với mục 1. Khi có khách:

| Bước | Ai làm | Việc |
| :---: | :--- | :--- |
| 1 | **Tomcat** | Nhận đường ống, đọc chữ, tách ra method, đường dẫn, header, thân. Gói tất cả vào một object `HttpServletRequest` |
| 2 | **Spring MVC** | Nhìn method và đường dẫn, tìm phương thức Java tương ứng, đổi chữ thành kiểu Java rồi gọi |
| 3 | **Code của bạn** | Làm việc của mình, trả về một object |
| 4 | **Jackson** | Đổi object thành chữ JSON |
| 5 | **Tomcat** | Viết dòng trạng thái, header, dòng trống, thân, rồi gửi đi |

Trước khi có Spring MVC, lập trình viên Java phải làm việc trực tiếp với `HttpServletRequest` trong những class gọi là **Servlet**. Spring MVC thật ra cũng là **một** Servlet, tên `DispatcherServlet`, đứng ra nhận hết rồi phân phát. Bài 7 đi sâu vào nó.

---

## 9. Đoán kết quả

### 9.1. Bấm đúp nút Đặt hàng

Khách nóng ruột bấm nút hai lần, trình duyệt gửi hai `POST /api/orders` y hệt nhau. Có mấy đơn hàng?

<details>
<summary><b>Xem đáp án</b></summary>

**Hai đơn.** POST không idempotent, và HTTP không nhớ gì nên máy chủ không biết đó là bấm nhầm. Cách chữa thường gặp: giao diện khóa nút sau khi bấm, và chắc chắn hơn là trình duyệt gửi kèm một mã duy nhất, máy chủ thấy mã trùng thì trả lại đơn cũ. Tìm hiểu thêm ở [thiết kế API trong thực tế](../web/03-api-design-in-practice.md).

</details>

### 9.2. 401 hay 403?

An đăng nhập bằng tài khoản **khách** rồi gọi `DELETE /api/products/1`. Trả mã gì?

<details>
<summary><b>Xem đáp án</b></summary>

**403.** Máy chủ biết rõ đó là ai, chỉ là người này không có quyền xóa. 401 dành cho người chưa đăng nhập, hoặc token đã hết hạn. Mẹo nhớ: 401 thì *đăng nhập đi*, 403 thì *đăng nhập lại cũng vô ích*.

</details>

### 9.3. Danh sách trống

`GET /api/products?category=99` mà danh mục 99 không có sản phẩm nào. Trả 404 hay 200?

<details>
<summary><b>Xem đáp án</b></summary>

**200 với mảng rỗng `[]`.** Câu hỏi là "cho xem danh sách những sản phẩm thỏa điều kiện", và danh sách đó tồn tại, chỉ là không có phần tử nào. 404 dành cho lúc hỏi một thứ **cụ thể** mà không có, như `/api/products/99`.

</details>

---

## 10. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| 405 Method Not Allowed | Đúng đường dẫn, sai method. Hay gặp: gõ địa chỉ POST vào thanh trình duyệt | Dùng Postman, chọn đúng method |
| 415 Unsupported Media Type | Gửi JSON mà thiếu `Content-Type: application/json` | Trong Postman chọn Body, raw, **JSON** |
| 400 với `JSON parse error` | JSON sai cú pháp: phẩy thừa, ngoặc đơn, thiếu ngoặc | Dán vào ô JSON của Postman, nó gạch đỏ chỗ sai |
| 404 mà code có viết | Sai chính tả đường dẫn, thừa `/` ở cuối, hoặc controller chưa được quét | So từng ký tự, xem lại bài 2 |
| `curl` trên PowerShell báo lỗi lạ | `curl` ở đó là tên khác của một lệnh khác | Gõ `curl.exe` |
| Trả 200 kèm nội dung báo lỗi | Thiết kế sai | Trả đúng mã 4xx |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **HTTP** là chữ theo mẫu: dòng đầu, các header, một dòng trống, thân.
> - **GET** xem, **POST** tạo, **PUT** thay toàn bộ, **PATCH** sửa một phần, **DELETE** xóa.
> - GET phải **an toàn**. GET, PUT, DELETE **gửi lại không sao**. POST thì có sao.
> - **2xx** ổn, **4xx** lỗi khách, **5xx** lỗi máy chủ. Mã trạng thái phải nói thật.
> - **401** chưa biết là ai, **403** biết nhưng không cho.
> - **REST:** đường dẫn là danh từ số nhiều, method là động từ, lọc và phân trang dùng tham số.
> - HTTP **không có trí nhớ**, khách phải tự xưng tên ở mỗi request.
> - Gỡ lỗi web: mở tab **Network** trước tiên.

**Trả lời phỏng vấn trong 30 giây:** *"REST là phong cách thiết kế API trong đó mọi thứ là tài nguyên có địa chỉ riêng, và dùng method HTTP để biểu thị hành động: GET để lấy, POST để tạo, PUT để thay toàn bộ, PATCH để sửa một phần, DELETE để xóa. GET phải an toàn, PUT và DELETE phải idempotent, còn POST thì không. Kết quả thể hiện qua status code: 201 khi tạo mới, 204 khi không có nội dung, 400 khi dữ liệu sai, 401 khi chưa xác thực, 403 khi không có quyền, 404 khi không tìm thấy, 409 khi xung đột."*

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 12.1. Dễ: Chọn method và mã

Với mỗi việc, chọn method, đường dẫn và mã trạng thái: (a) xem thông tin danh mục số 3; (b) thêm một đánh giá cho sản phẩm 5; (c) đổi ảnh đại diện; (d) đăng ký bằng email đã có người dùng; (e) xóa đánh giá số 9.

<details>
<summary><b>Gợi ý</b></summary>

Tìm danh từ trước: danh mục, đánh giá, ảnh đại diện, người dùng.

</details>

<details>
<summary><b>Lời giải</b></summary>

| Việc | Method và đường dẫn | Mã |
| :--- | :--- | :---: |
| a | `GET /api/categories/3` | 200 |
| b | `POST /api/products/5/reviews` | 201 |
| c | `PUT /api/me/avatar` | 200 hoặc 204 |
| d | `POST /api/auth/register` | **409** |
| e | `DELETE /api/reviews/9` | 204 |

Câu c dùng `PUT` vì thay hẳn ảnh cũ bằng ảnh mới, gửi lại lần nữa cũng không sao.

</details>

### 12.2. Vừa: Tìm lỗi trong JSON

Đoạn JSON sau có năm lỗi. Tìm và sửa:

```text
{
  name: "Chuột không dây",
  'price': 250.000,
  "tags": ["bluetooth", "pin sạc",],
  "available": True,    // còn hàng
}
```

<details>
<summary><b>Gợi ý</b></summary>

Đi từng dòng, so với mục 5.2.

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `name` thiếu ngoặc kép. 2. `'price'` dùng ngoặc đơn. 3. `250.000` là số 250 chấm không, không phải hai trăm năm mươi nghìn: JSON không có dấu phân cách hàng nghìn. 4. Dấu phẩy thừa sau `"pin sạc"` và ở cuối object. 5. `True` phải viết thường, và JSON không có ghi chú.

```json
{
  "name": "Chuột không dây",
  "price": 250000,
  "tags": ["bluetooth", "pin sạc"],
  "available": true
}
```

Lỗi số 3 nguy hiểm nhất: JSON vẫn **hợp lệ**, chỉ là giá thành 250 đồng.

</details>

### 12.3. Khó: Máy chủ hiểu đường dẫn

Mở rộng máy chủ socket ở mục 1.1: đọc dòng đầu để lấy đường dẫn, `/time` thì trả giờ hiện tại, địa chỉ khác thì trả `404`. Sau đó nhìn lại code và chỉ ra đoạn nào chính là "bảng địa chỉ" mà `@GetMapping` làm giúp bạn.

<details>
<summary><b>Gợi ý</b></summary>

Dòng đầu tách bằng dấu cách ra ba phần: method, đường dẫn, phiên bản. Bảng địa chỉ có thể là một `Map` từ `"GET /time"` tới một hàm.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.net.ServerSocket;
import java.net.Socket;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.charset.StandardCharsets;
import java.util.Map;
import java.util.function.Supplier;

public class Main {
    static final Map<String, Supplier<String>> ROUTES = Map.of(             // ĐÂY: bảng địa chỉ
            "GET /time", () -> "09:30",
            "GET /shop", () -> "An Shop");

    static void serveOne(ServerSocket server) {
        try (Socket socket = server.accept()) {
            var in = new BufferedReader(new InputStreamReader(socket.getInputStream(), StandardCharsets.UTF_8));
            String[] first = in.readLine().split(" ");                       // [GET, /time, HTTP/1.1]
            Supplier<String> handler = ROUTES.get(first[0] + " " + first[1]);
            String status = handler == null ? "404 Not Found" : "200 OK";
            String body = handler == null ? "no such page" : handler.get();
            String response = "HTTP/1.1 " + status + "\r\nContent-Length: " + body.length() + "\r\nConnection: close\r\n\r\n" + body;
            socket.getOutputStream().write(response.getBytes(StandardCharsets.UTF_8));
        } catch (Exception e) {
            throw new IllegalStateException(e);
        }
    }

    public static void main(String[] args) throws Exception {
        try (ServerSocket server = new ServerSocket(8082)) {
            HttpClient client = HttpClient.newBuilder().version(HttpClient.Version.HTTP_1_1).build();
            for (String path : new String[]{"/time", "/shop", "/abc"}) {
                Thread worker = new Thread(() -> serveOne(server));
                worker.start();
                HttpRequest request = HttpRequest.newBuilder(URI.create("http://localhost:8082" + path)).build();
                HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
                worker.join();
                System.out.println(path + " -> " + response.statusCode() + " " + response.body());
            }
        }
    }
}
```

**Kết quả:**

```text
/time -> 200 09:30
/shop -> 200 An Shop
/abc -> 404 no such page
```

`ROUTES` chính là thứ Spring MVC dựng lên lúc khởi động, bằng cách đọc mọi `@GetMapping`, `@PostMapping` trong các controller. Mỗi khi có khách, nó chỉ việc tra bảng.

</details>

---

## 13. Câu hỏi ôn tập

### HTTP

<details>
<summary><b>Câu 1:</b> HTTP là gì?</summary>

Là quy ước về cách viết request và response dưới dạng chữ, để trình duyệt và máy chủ hiểu nhau.

</details>

<details>
<summary><b>Câu 2:</b> Một request gồm những phần nào?</summary>

Dòng đầu có method, đường dẫn và phiên bản; các header; một dòng trống; rồi tới thân nếu có.

</details>

<details>
<summary><b>Câu 3:</b> Dòng trống trong request có tác dụng gì?</summary>

Đánh dấu hết phần header, từ đó trở đi là thân.

</details>

<details>
<summary><b>Câu 4:</b> Header dùng để làm gì? Cho hai ví dụ.</summary>

Mang thông tin kèm theo, ví dụ `Content-Type` cho biết thân viết dạng gì, `Accept` cho biết muốn nhận dạng gì.

</details>

<details>
<summary><b>Câu 5:</b> "HTTP không có trí nhớ" nghĩa là gì?</summary>

Mỗi request độc lập, máy chủ xử lý xong là quên, nên khách phải tự xưng tên ở mỗi lần gửi.

</details>

<details>
<summary><b>Câu 6:</b> Ai trong ứng dụng Spring Boot đọc những dòng chữ HTTP?</summary>

Tomcat đọc và gói lại thành object, rồi Spring MVC tìm phương thức Java phù hợp để gọi.

</details>

### Method

<details>
<summary><b>Câu 7:</b> Kể năm method và ý nghĩa.</summary>

GET xem, POST tạo mới, PUT thay toàn bộ, PATCH sửa một phần, DELETE xóa.

</details>

<details>
<summary><b>Câu 8:</b> PUT khác PATCH thế nào?</summary>

PUT gửi đầy đủ và thay cả tài nguyên. PATCH chỉ gửi phần cần sửa.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không được dùng GET để xóa dữ liệu?</summary>

Trình duyệt, công cụ tìm kiếm và máy chủ trung gian coi GET là an toàn, có thể tự gửi mà không ai bấm.

</details>

<details>
<summary><b>Câu 10:</b> Idempotent là gì?</summary>

Gửi một lần hay nhiều lần thì trạng thái cuối cùng như nhau.

</details>

<details>
<summary><b>Câu 11:</b> Method nào không idempotent?</summary>

POST. PATCH thì tùy nội dung, như "tăng thêm 10" là không.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao DELETE được coi là idempotent dù lần hai trả về 404?</summary>

Vì trạng thái cuối trên máy chủ vẫn như nhau: thứ đó không còn. Mã trả về có thể khác.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao đăng nhập dùng POST chứ không dùng GET?</summary>

Mật khẩu nằm trong thân nên không lộ trên đường dẫn, và nó tạo ra một phiên mới.

</details>

### Mã trạng thái

<details>
<summary><b>Câu 14:</b> Chữ số đầu 2, 4, 5 cho biết điều gì?</summary>

2 là thành công, 4 là lỗi do request của khách, 5 là lỗi phía máy chủ.

</details>

<details>
<summary><b>Câu 15:</b> Tạo mới thành công nên trả mã nào?</summary>

201 Created.

</details>

<details>
<summary><b>Câu 16:</b> 204 dùng khi nào?</summary>

Thành công nhưng không có nội dung trả về, thường sau khi xóa.

</details>

<details>
<summary><b>Câu 17:</b> 401 và 403 khác nhau thế nào?</summary>

401 là chưa xác thực, máy chủ chưa biết là ai. 403 là đã biết nhưng không có quyền.

</details>

<details>
<summary><b>Câu 18:</b> 400 và 409 khác nhau thế nào?</summary>

400 là dữ liệu gửi lên sai. 409 là dữ liệu đúng nhưng xung đột với trạng thái hiện tại, như hết hàng.

</details>

<details>
<summary><b>Câu 19:</b> Khi nào khách nhận mã 500?</summary>

Khi code máy chủ ném lỗi mà không ai xử lý.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao không nên trả 200 kèm thông báo lỗi trong thân?</summary>

Bên nhận xem mã trước, thấy 200 là coi như thành công và bỏ qua lỗi.

</details>

### JSON

<details>
<summary><b>Câu 21:</b> JSON khác object Java ở điểm nào?</summary>

JSON là chữ, để truyền đi và ngôn ngữ nào cũng đọc được. Object Java nằm trong bộ nhớ của chương trình.

</details>

<details>
<summary><b>Câu 22:</b> Kể ba lỗi cú pháp JSON hay gặp.</summary>

Tên trường thiếu ngoặc kép, phẩy thừa ở cuối, và viết ghi chú trong JSON.

</details>

<details>
<summary><b>Câu 23:</b> JSON biểu diễn ngày tháng thế nào?</summary>

Không có kiểu riêng, thường viết chữ theo chuẩn ISO như `2026-12-28T09:30:00`.

</details>

### REST

<details>
<summary><b>Câu 24:</b> REST là gì?</summary>

Là phong cách thiết kế API: mọi thứ là tài nguyên có địa chỉ, dùng method HTTP để nói muốn làm gì.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao đường dẫn nên là danh từ?</summary>

Vì động từ đã nằm ở method. Nhờ vậy các API thống nhất và đoán được.

</details>

<details>
<summary><b>Câu 26:</b> Khi nào dùng đường dẫn, khi nào dùng tham số sau dấu hỏi?</summary>

Đường dẫn để chỉ đích danh tài nguyên. Tham số để lọc, sắp xếp, phân trang.

</details>

<details>
<summary><b>Câu 27:</b> Danh sách không có phần tử nào thì trả mã gì?</summary>

200 với mảng rỗng, vì danh sách đó vẫn tồn tại.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao hủy đơn lại dùng <code>POST /orders/{id}/cancel</code>?</summary>

Hủy là một hành động có nhiều hệ quả như trả hàng về kho, không đơn giản là sửa một trường.

</details>

<details>
<summary><b>Câu 29:</b> Khách xem đơn của người khác thì nên trả 403 hay 404?</summary>

Nên trả 404 để không tiết lộ rằng đơn đó có tồn tại.

</details>

<details>
<summary><b>Câu 30:</b> Khi giao diện không hiện dữ liệu, bước kiểm tra đầu tiên là gì?</summary>

Mở tab Network của trình duyệt xem request có được gửi không, mã trạng thái và nội dung trả về là gì.

</details>

---

| [« Bài 5: Tự cấu hình](./05-auto-configuration.md) | [Về đầu trang](#bài-6-http-rest-và-json-http-and-rest) | [Bài 7: Spring MVC »](./07-spring-mvc.md) |
| :--- | :---: | ---: |
