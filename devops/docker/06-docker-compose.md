# Bài 6: Chạy nhiều container bằng một lệnh (Docker Compose)

> **Docker · Bài 6**
>
> Ứng dụng thật hiếm khi chỉ có một container. Ở bài 5, bạn đã phải gõ năm lệnh dài, đúng thứ tự, chỉ để chạy một ví dụ nhỏ. Docker Compose gom tất cả vào **một file**, và chạy bằng **một lệnh**: `docker compose up`.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết file `compose.yaml` từ con số không
- [x] Chuyển một lệnh `docker run` dài thành vài dòng trong file
- [x] Chạy ứng dụng Java cùng MySQL bằng một lệnh
- [x] Sửa lỗi kinh điển: ứng dụng chạy trước khi database sẵn sàng
- [x] Để mật khẩu ngoài file, và dùng thành thạo các lệnh hằng ngày

**Bản đồ bài học:**

```mermaid
mindmap
  root((Compose))
    Viết file
      services
      ports
      environment
      volumes
    Tự có sẵn
      Mạng riêng
      Gọi bằng tên
    Đúng thứ tự
      healthcheck
      depends_on
    Cấu hình
      File env
      Nhiều file
    Hằng ngày
      up
      logs
      down
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đừng chép cả file `compose.yaml` một lần. Viết từng service, chạy được rồi mới thêm cái tiếp theo.
> 2. Khi dạy, chiếu lệnh `docker run` bên trái, file Compose bên phải, rồi nối từng phần tương ứng với nhau.
> 3. Cho cả lớp cố tình làm sai thụt lề một dòng để làm quen với thông báo lỗi. Đây là lỗi sẽ gặp nhiều nhất.

> [!NOTE]
> **Kiến thức cần có trước:** viết được Dockerfile ([bài 3](./03-images-and-dockerfile.md)), hiểu volume ([bài 4](./04-volumes.md)) và mạng ([bài 5](./05-networks.md)).
>
> **Cách đọc khung lệnh:** dòng bắt đầu bằng `$` là lệnh bạn gõ (**không gõ dấu `$`**), các dòng còn lại là kết quả máy in ra. Dấu `...` là phần đã lược bớt.
>
> **Môi trường:** Docker Compose v5, có sẵn trong Docker Desktop và gói `docker-compose-plugin` trên Linux. Phần kết quả của `docker compose up` đã được rút gọn, trên máy bạn nó hiện dạng danh sách chạy trực tiếp.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [File compose đầu tiên](#1-file-compose-đầu-tiên)
2. [YAML trong ba phút](#2-yaml-trong-ba-phút)
3. [Ứng dụng cùng database](#3-ứng-dụng-cùng-database)
4. [Database chưa sẵn sàng](#4-database-chưa-sẵn-sàng)
5. [Lệnh hằng ngày](#5-lệnh-hằng-ngày)
6. [Đưa mật khẩu ra ngoài](#6-đưa-mật-khẩu-ra-ngoài)
7. [Dữ liệu, mạng và công cụ kèm theo](#7-dữ-liệu-mạng-và-công-cụ-kèm-theo)
8. [Khi project lớn dần](#8-khi-project-lớn-dần)
9. [Ví dụ tổng hợp: quán ăn ở bài 5, viết lại](#9-ví-dụ-tổng-hợp-quán-ăn-ở-bài-5-viết-lại)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Mỗi sáng mở quán, An phải dặn từng người: "Bếp vào trước, bật nước dùng. Nước sôi rồi thì phục vụ mới ra kê bàn. Thu ngân ngồi quầy, nhớ lấy chìa khóa két." Hôm nào An ốm là quán loạn.

An viết tất cả lên **một tờ phân công** dán ở cửa: có những ai, mỗi người làm gì, ai phải chờ ai. Từ đó chỉ cần hô một tiếng "**Mở quán!**", mọi người tự vào vị trí. Tối đến hô "**Đóng quán!**" là dọn sạch.

![Trước đây An dặn từng người mỗi sáng, giờ có tờ phân công dán ở cửa, chỉ cần hô mở quán](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/06-story.png)

Tờ phân công là file **`compose.yaml`**. "Mở quán" là `docker compose up`. "Đóng quán" là `docker compose down`.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Docker Compose** | Công cụ chạy nhiều container theo một file | Người quản lý ca |
| **`compose.yaml`** | File mô tả các container và cách chúng nối với nhau | Tờ phân công |
| **Service** | Một vai trong hệ thống, như `api` hay `db` | Một vị trí: bếp, thu ngân |
| **Project** | Cả nhóm service trong một file | Cả quán |
| **YAML** | Kiểu file cấu hình, phân cấp bằng cách **thụt lề** | Mục lục có mục lớn, mục nhỏ |
| **Healthcheck** | Câu hỏi định kỳ "ổn không?" gửi tới container | Nếm thử nước dùng đã được chưa |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 5 | Chạy được ứng dụng cùng database bằng một lệnh |
| **Lần hai** | 6, 7, 9 | Giấu mật khẩu, làm việc hằng ngày trôi chảy |
| **Khi ôn phỏng vấn** | 8 | Tách cấu hình cho từng môi trường, bật tắt từng nhóm |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. File compose đầu tiên

### 1.1. Viết và chạy

Tạo thư mục `my-web`, bên trong có file `compose.yaml`:

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
```

Đứng trong thư mục đó:

```console
$ docker compose up -d
Network my-web_default Created
Container my-web-web-1 Started
```

```console
$ docker compose ps
NAME           IMAGE     COMMAND                  SERVICE   CREATED        STATUS        PORTS
my-web-web-1   nginx     "/docker-entrypoint.…"   web       1 second ago   Up 1 second   0.0.0.0:8080->80/tcp
$ docker compose down
Container my-web-web-1 Removed
Network my-web_default Removed
```

- `up -d`: tạo và chạy mọi thứ trong file, chạy ngầm.
- `down`: dừng và **xóa** container cùng mạng đã tạo.

Compose tự đặt tên theo kiểu `thư-mục-service-số`: `my-web-web-1`. Nó cũng tự tạo luôn một mạng riêng tên `my-web_default`.

### 1.2. So với docker run

![Từng phần của lệnh docker run ứng với một dòng trong file compose](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/06-run-to-compose.png)

| `docker run` | `compose.yaml` |
| :--- | :--- |
| `nginx` | `image: nginx` |
| `--name web` | Tên service, viết ngay dưới `services:` |
| `-p 8080:80` | `ports:` |
| `-e KEY=VALUE` | `environment:` |
| `-v db-data:/var/lib/mysql` | `volumes:` |
| `--network ...` | Không cần, Compose tự tạo |
| `--restart unless-stopped` | `restart: unless-stopped` |
| `docker build -t app .` | `build: .` |
| `-d` | Gõ ở lệnh `up -d` |

---

## 2. YAML trong ba phút

Compose dùng YAML. Chỉ có ba quy tắc:

**1. Thụt lề nói lên ai thuộc về ai.** Dùng **dấu cách**, thường là 2 dấu. **Không dùng phím Tab.**

```yaml
services:          # cấp 1
  web:             # cấp 2: web thuộc về services
    image: nginx   # cấp 3: image thuộc về web
```

**2. Sau dấu hai chấm phải có một dấu cách:** `image: nginx`, không phải `image:nginx`.

**3. Danh sách thì mỗi phần tử có dấu gạch đầu dòng:**

```yaml
ports:
  - "8080:80"
  - "8443:443"
```

> Số cổng nên đặt trong ngoặc kép, để YAML không hiểu nhầm thành kiểu dữ liệu khác.

Viết xong chưa chắc đúng? Hỏi Compose trước khi chạy:

```yaml
services:
  web:
    image: nginx
   ports:              # thụt thiếu một dấu cách
      - "8080:80"
```

```console
$ docker compose config
yaml: line 4: did not find expected key
```

`docker compose config` đọc file, báo lỗi nếu có, còn không thì in ra bản đầy đủ mà Compose hiểu được.

> Trên mạng còn nhiều file bắt đầu bằng `version: "3.8"` và đặt tên `docker-compose.yml`. Đó là kiểu cũ. Dòng `version` giờ không cần nữa, còn tên cũ vẫn chạy được.

---

## 3. Ứng dụng cùng database

### 3.1. Dự án mẫu: sổ góp ý

Một ứng dụng Java nhỏ: khách gửi góp ý, ứng dụng lưu vào MySQL, ai cũng xem được. Thư mục như sau:

```text
pho-app/
├── compose.yaml
├── api/
│   ├── App.java
│   └── Dockerfile
└── db/
    └── init.sql
```

<details>
<summary><b>Bấm để mở <code>api/App.java</code></b></summary>

```java
import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpServer;
import java.net.InetAddress;
import java.net.InetSocketAddress;
import java.sql.*;

public class App {
    // Cấu hình lấy từ biến môi trường, không viết cứng trong code
    static final String URL = System.getenv("DB_URL");
    static final String USER = System.getenv("DB_USER");
    static final String PASSWORD = System.getenv("DB_PASSWORD");

    public static void main(String[] args) throws Exception {
        try (Connection c = connect()) {                        // không nối được database thì dừng luôn
            System.out.println("Connected to database");
        }
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 0);
        server.createContext("/api/feedback", App::feedback);
        server.createContext("/health", App::health);
        server.start();
        System.out.println("Server started on port 8080");
    }

    static Connection connect() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }

    // GET: xem góp ý.  POST: thêm góp ý
    static void feedback(HttpExchange ex) {
        try (Connection c = connect()) {
            if (ex.getRequestMethod().equals("POST")) {
                String message = new String(ex.getRequestBody().readAllBytes(), "UTF-8");
                PreparedStatement ps = c.prepareStatement("INSERT INTO feedback (message) VALUES (?)");
                ps.setString(1, message);
                ps.executeUpdate();
                reply(ex, 201, "saved\n");
                return;
            }
            StringBuilder out = new StringBuilder("served by " + InetAddress.getLocalHost().getHostName() + "\n");
            ResultSet rs = c.createStatement().executeQuery("SELECT id, message FROM feedback ORDER BY id");
            while (rs.next()) out.append(rs.getInt("id")).append(". ").append(rs.getString("message")).append("\n");
            reply(ex, 200, out.toString());
        } catch (Exception e) {
            System.out.println("ERROR " + e.getMessage());
            reply(ex, 500, "error\n");
        }
    }

    static void health(HttpExchange ex) {
        try (Connection c = connect()) { reply(ex, 200, "ok\n"); }
        catch (Exception e) { reply(ex, 500, "database down\n"); }
    }

    static void reply(HttpExchange ex, int status, String text) {
        try (ex) {
            byte[] body = text.getBytes("UTF-8");
            ex.getResponseHeaders().set("Content-Type", "text/plain; charset=utf-8");
            ex.sendResponseHeaders(status, body.length);
            ex.getResponseBody().write(body);
        } catch (Exception e) {
            System.out.println("ERROR " + e.getMessage());
        }
    }
}
```

</details>

Bạn **không cần hiểu hết** đoạn Java này. Chỉ cần biết ba điều:

- Nó đọc địa chỉ database từ biến môi trường `DB_URL`, `DB_USER`, `DB_PASSWORD`.
- Lúc khởi động, nó nối thử vào database. **Không nối được thì dừng luôn.**
- `GET /api/feedback` để xem, `POST /api/feedback` để gửi góp ý.

File `api/Dockerfile`, dạng multi-stage đã học ở bài 3:

```dockerfile
FROM eclipse-temurin:21-jdk-noble AS build
WORKDIR /src
COPY App.java .
RUN javac -d out App.java

FROM eclipse-temurin:21-jre-noble
RUN apt-get update && apt-get install -y --no-install-recommends libmariadb-java curl
WORKDIR /app
COPY --from=build /src/out .
RUN useradd --system app
USER app
EXPOSE 8080
CMD ["java", "-cp", ".:/usr/share/java/mariadb-java-client.jar", "App"]
```

Dòng `apt-get install libmariadb-java` cài thư viện để Java nói chuyện được với MySQL. (Ở project thật, Maven hay Gradle lo việc này. `noble` là tên của Ubuntu 24.04, ghi rõ ra để thư viện luôn cùng một bản.)

File `db/init.sql`:

```sql
SET NAMES utf8mb4;

CREATE TABLE feedback (
    id INT AUTO_INCREMENT PRIMARY KEY,
    message VARCHAR(200) NOT NULL
) CHARACTER SET utf8mb4;

INSERT INTO feedback (message) VALUES ('Phở ngon, nước trong');
```

### 3.2. Bản nháp đầu tiên

File `compose.yaml`:

```yaml
services:
  api:
    build: ./api
    ports:
      - "8080:8080"
    environment:
      DB_URL: jdbc:mariadb://db:3306/pho?allowPublicKeyRetrieval=true
      DB_USER: app
      DB_PASSWORD: secret

  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: root-secret
      MYSQL_DATABASE: pho
      MYSQL_USER: app
      MYSQL_PASSWORD: secret
    volumes:
      - db-data:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro

volumes:
  db-data:
```

![Compose tạo mạng riêng, trong đó api gọi db bằng tên, api mở cổng 8080 còn db thì không](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/06-api-db.png)

Đọc file này, bạn sẽ thấy lại toàn bộ kiến thức các bài trước:

- `build: ./api`: build image từ Dockerfile trong thư mục `api`.
- `db:3306` trong `DB_URL`: gọi service `db` **bằng tên**. Compose đã cho cả hai vào chung một mạng.
- `db` **không có** `ports`: bên ngoài không gọi vào được.
- `MYSQL_USER: app`: tạo sẵn một tài khoản thường cho ứng dụng, thay vì dùng `root`.
- `volumes:` ở **cuối file, sát lề trái**: nơi khai báo các volume có tên.

Chạy thử:

```console
$ docker compose up -d
Volume pho-app_db-data Created
Network pho-app_default Created
Container pho-app-db-1 Started
Container pho-app-api-1 Started
```

```console
$ docker compose ps -a --format "table {{.Service}}\t{{.Status}}"
SERVICE   STATUS
api       Exited (1) 4 seconds ago
db        Up 5 seconds
$ docker compose logs api
api-1  | Exception in thread "main" java.sql.SQLNonTransientConnectionException: Could not connect to address=(host=db)(port=3306)(type=master) : Socket fail to connect to host:db, port:3306. Connection refused (connect failed)
api-1  | 	at org.mariadb.jdbc.internal.util.exceptions.ExceptionFactory.createException(ExceptionFactory.java:73)
api-1  | 	at org.mariadb.jdbc.internal.util.exceptions.ExceptionFactory.create(ExceptionFactory.java:197)
api-1  | 	at org.mariadb.jdbc.internal.protocol.AbstractConnectProtocol.connectWithoutProxy(AbstractConnectProtocol.java:1394)
...
```

Dòng đầu tiên của log đã nói rõ: *Connection refused*. `api` đã chết, dù cấu hình đúng hết. Vì sao?

---

## 4. Database chưa sẵn sàng

### 4.1. Chuyện gì đã xảy ra?

![Container db đã chạy nhưng MySQL cần thêm vài giây để chuẩn bị, api gọi quá sớm nên bị từ chối](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/06-startup-race.png)

Container `db` **đã chạy**, nhưng MySQL bên trong còn đang chuẩn bị. `api` khởi động nhanh hơn, gọi vào quá sớm và bị từ chối. Bếp đã có người, nhưng nước chưa sôi.

Nhiều bạn sửa bằng `depends_on: [db]`. Cách đó **chưa đủ**: nó chỉ chờ container `db` *được khởi động*, không chờ MySQL *sẵn sàng*.

### 4.2. Cách sửa đúng

Hai bước: cho Compose biết thế nào là "MySQL đã sẵn sàng" (`healthcheck`), rồi bảo `api` chờ tới lúc đó (`service_healthy`).

```yaml
services:
  api:
    build: ./api
    ports:
      - "8080:8080"
    environment:
      DB_URL: jdbc:mariadb://db:3306/pho?allowPublicKeyRetrieval=true
      DB_USER: app
      DB_PASSWORD: secret
    depends_on:
      db:
        condition: service_healthy        # chờ tới khi db khỏe

  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: root-secret
      MYSQL_DATABASE: pho
      MYSQL_USER: app
      MYSQL_PASSWORD: secret
    volumes:
      - db-data:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:                          # thế nào là khỏe?
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-uapp", "-psecret"]
      interval: 3s
      timeout: 3s
      retries: 20

volumes:
  db-data:
```

| Dòng | Nghĩa |
| :--- | :--- |
| `test` | Lệnh chạy **bên trong** container `db`. Thành công (mã 0) là khỏe |
| `interval: 3s` | Cứ 3 giây hỏi một lần |
| `retries: 20` | Sai 20 lần liên tiếp mới coi là bệnh |
| `condition: service_healthy` | `api` chỉ khởi động khi `db` khỏe |

> Vì sao là `-h 127.0.0.1`? Lần đầu chạy, MySQL bật một bản tạm để nạp dữ liệu, bản này chưa nhận kết nối mạng. Gọi qua `127.0.0.1` thì chỉ khi bản chính thức lên mới trả lời.

```console
$ docker compose up -d
Volume pho-app_db-data Created
Network pho-app_default Created
Container pho-app-db-1 Healthy
Container pho-app-api-1 Started
$ docker compose ps --format "table {{.Service}}\t{{.Status}}"
SERVICE   STATUS
api       Up Less than a second
db        Up 9 seconds (healthy)
```

```console
$ docker compose logs api
api-1  | Connected to database
api-1  | Server started on port 8080
```

`db` có chữ `(healthy)`, và `api` đã nối được. Dùng thử:

```console
$ curl -s localhost:8080/api/feedback
served by 1b84c2b681d1
1. Phở ngon, nước trong
$ curl -s -X POST -d "Cho thêm hành nhé" localhost:8080/api/feedback
saved
$ curl -s localhost:8080/api/feedback
served by 1b84c2b681d1
1. Phở ngon, nước trong
2. Cho thêm hành nhé
```

Dòng đầu cho biết container nào trả lời. Bạn vừa chạy trọn một ứng dụng có database bằng **một lệnh**.

---

## 5. Lệnh hằng ngày

Mọi lệnh đều gõ ở thư mục có `compose.yaml`:

| Muốn | Lệnh |
| :--- | :--- |
| Bật tất cả | `docker compose up -d` |
| Bật và build lại image | `docker compose up -d --build` |
| Xem ai đang chạy | `docker compose ps` |
| Xem log tất cả, theo dõi liên tục | `docker compose logs -f` |
| Xem log một service | `docker compose logs -f api` |
| Vào trong một service | `docker compose exec db bash` |
| Khởi động lại một service | `docker compose restart api` |
| Dừng, giữ nguyên container | `docker compose stop` |
| Dừng và xóa container, mạng | `docker compose down` |
| Xóa **cả dữ liệu** | `docker compose down -v` |

### 5.1. Sửa code thì sao?

Đổi chữ `saved` trong `App.java` thành `da luu, cam on ban`. `up -d` **không tự biết** code của bạn đã đổi, phải thêm `--build`:

```console
$ docker compose up -d --build
Image pho-app-api Built
Container pho-app-api-1 Recreated
Container pho-app-db-1 Healthy
Container pho-app-api-1 Started
```

```console
$ curl -s -X POST -d "Phục vụ nhanh" localhost:8080/api/feedback
da luu, cam on ban
```

Để ý: chỉ `api` có dòng `Recreated` (tạo lại), `db` vẫn chạy nguyên. Compose chỉ động vào thứ **có thay đổi**. Đổi `compose.yaml` cũng vậy: cứ `up -d` lại là nó tự so và cập nhật.

### 5.2. stop, down, down -v

![stop giữ container, down xóa container nhưng giữ volume, down -v xóa cả dữ liệu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/06-stop-down.png)

```console
$ docker compose down
Container pho-app-api-1 Removed
Container pho-app-db-1 Removed
Network pho-app_default Removed
$ docker compose up -d
Network pho-app_default Created
Container pho-app-db-1 Healthy
Container pho-app-api-1 Started
```

```console
$ curl -s localhost:8080/api/feedback
served by f3fb0aed1ddd
1. Phở ngon, nước trong
2. Cho thêm hành nhé
3. Phục vụ nhanh
```

Container là cái mới, góp ý vẫn đủ, vì volume `db-data` còn đó.

> [!CAUTION]
> `docker compose down -v` xóa luôn volume, tức là **mất sạch database**. Chỉ dùng khi muốn làm lại từ đầu.

---

## 6. Đưa mật khẩu ra ngoài

### 6.1. File .env

Viết mật khẩu thẳng trong `compose.yaml` rồi đẩy lên GitHub là lộ. Hãy tạo file `.env` cạnh nó:

```text
DB_PASSWORD=secret
DB_ROOT_PASSWORD=root-secret
API_PORT=8080
```

Trong `compose.yaml`, chỗ nào cần thì viết `${TÊN}`. Compose **tự đọc** file `.env` cùng thư mục:

```yaml
services:
  api:
    build: ./api
    ports:
      - "${API_PORT:-8080}:8080"          # không có API_PORT thì dùng 8080
    environment:
      DB_URL: jdbc:mariadb://db:3306/pho?allowPublicKeyRetrieval=true
      DB_USER: app
      DB_PASSWORD: ${DB_PASSWORD:?chua dat DB_PASSWORD}
    depends_on:
      db:
        condition: service_healthy

  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD:?chua dat DB_ROOT_PASSWORD}
      MYSQL_DATABASE: pho
      MYSQL_USER: app
      MYSQL_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db-data:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-uapp", "-p${DB_PASSWORD}"]
      interval: 3s
      timeout: 3s
      retries: 20

volumes:
  db-data:
```

| Cách viết | Nghĩa |
| :--- | :--- |
| `${DB_PASSWORD}` | Lấy giá trị. Không có thì để trống |
| `${API_PORT:-8080}` | Không có thì dùng `8080` |
| `${DB_PASSWORD:?loi nhan}` | Không có thì **báo lỗi và dừng** |

Thử giấu file `.env` đi:

```console
$ docker compose up -d
error while interpolating services.api.environment.DB_PASSWORD: required variable DB_PASSWORD is missing a value: chua dat DB_PASSWORD
error while interpolating services.db.environment.MYSQL_ROOT_PASSWORD: required variable DB_ROOT_PASSWORD is missing a value: chua dat DB_ROOT_PASSWORD
```

Báo lỗi sớm và rõ ràng thì tốt hơn nhiều so với chạy lên với mật khẩu rỗng.

### 6.2. Chia sẻ mà không lộ

- Ghi `.env` vào **`.gitignore`**.
- Tạo file `.env.example` có đủ tên biến nhưng giá trị để trống, và đẩy file này lên Git. Người mới chép thành `.env` rồi tự điền.

> **Hai file dễ nhầm:** `.env` là để Compose thay vào chỗ `${...}`. Còn `env_file:` trong một service là đưa cả file thành biến môi trường **bên trong container**. Hai chuyện khác nhau.

---

## 7. Dữ liệu, mạng và công cụ kèm theo

**Vào MySQL** của project:

```console
$ docker compose exec db mysql -uapp -psecret --default-character-set=utf8mb4 pho -e "SELECT * FROM feedback;"
mysql: id	message
1	Phở ngon, nước trong
2	Cho thêm hành nhé
3	Phục vụ nhanh
```

**Cần nối Workbench** thì mở cổng, chỉ cho máy mình:

```yaml
  db:
    ports:
      - "127.0.0.1:3307:3306"
```

**Tách mạng** như ở [bài 5, mục 5](./05-networks.md#5-tách-mạng-để-giấu-database) cũng chỉ thêm vài dòng: khai báo `networks:` ở cuối file, rồi ghi tên mạng vào từng service. Phần lớn project nhỏ dùng mạng mặc định của Compose là đủ.

---

## 8. Khi project lớn dần

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Mỗi môi trường một file

Máy bạn cần mở cổng database để xem, máy chủ thì không. Đừng chép ra hai file gần giống nhau. Compose tự ghép `compose.yaml` với `compose.override.yaml` nếu có:

```yaml
services:
  db:
    ports:
      - "127.0.0.1:3307:3306"
```
```console
$ docker compose up -d
Container pho-app-api-1 Running
Container pho-app-db-1 Recreated
Container pho-app-db-1 Healthy
$ docker compose port db 3306
127.0.0.1:3307
```

Trên máy chủ, chỉ định rõ file để bỏ qua file ghi đè:

```bash
docker compose -f compose.yaml up -d
```

Hai file được **ghép**, không phải file sau thay hẳn file trước: `db` vẫn giữ nguyên image, volume, biến môi trường khai báo ở `compose.yaml`, chỉ thêm phần `ports`. Để ý trong kết quả, chỉ `db` bị tạo lại (`Recreated`) vì chỉ nó thay đổi, còn `api` vẫn chạy tiếp (`Running`). Muốn xem bản đã ghép xong thì gõ `docker compose config`.

### 8.2. Bật thêm khi cần: profiles

Có những service chỉ thỉnh thoảng mới dùng, ví dụ công cụ sao lưu. Gắn `profiles` thì bình thường nó nằm yên:

```yaml
services:
  backup:
    image: mysql:8.4
    profiles: ["tools"]
    command: mysqldump -h db -uapp -psecret --no-tablespaces -r /backup/pho.sql pho
    volumes:
      - ./backup:/backup
```

```console
$ docker compose run --rm backup
 Container pho-app-backup-run-f89ddc245ade Creating
 Container pho-app-backup-run-f89ddc245ade Created
$ ls backup
pho.sql
```

`docker compose run --rm backup` chạy service đó một lần rồi xóa container.

### 8.3. Tự cập nhật khi sửa code

`docker compose watch` theo dõi file trên máy bạn, tự build lại hoặc chép vào container khi có thay đổi. Rất hợp với frontend. Cách cấu hình xem ở [tài liệu chính thức](https://docs.docker.com/compose/how-tos/file-watch/).

---

## 9. Ví dụ tổng hợp: quán ăn ở bài 5, viết lại

Ở [bài 5, mục 9](./05-networks.md#9-ví-dụ-tổng-hợp-lễ-tân-chia-khách), dựng lễ tân cùng hai quầy cần **một lệnh tạo mạng, ba lệnh `docker run` dài, hai lệnh dọn dẹp**. Giờ gom vào một file, dùng lại nguyên `gateway.conf` cũ:

```yaml
services:
  gateway:
    image: nginx
    ports:
      - "8080:80"
    volumes:
      - ./gateway.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - pho-stall
      - tea-stall

  pho-stall:
    image: nginx
    volumes:
      - ./pho:/usr/share/nginx/html:ro

  tea-stall:
    image: nginx
    volumes:
      - ./tea:/usr/share/nginx/html:ro
```
```console
$ docker compose up -d
Network quan-an_default Created
Container quan-an-pho-stall-1 Started
Container quan-an-tea-stall-1 Started
Container quan-an-gateway-1 Started
```

```console
$ curl -s localhost:8080/pho
Quay pho: pho bo 45000
$ curl -s localhost:8080/tra
Quay tra: tra da 3000
$ docker compose down
Container quan-an-gateway-1 Removed
Container quan-an-pho-stall-1 Removed
Container quan-an-tea-stall-1 Removed
Network quan-an_default Removed
```

Ở đây `depends_on` viết gọn là đủ: nginx cần tra được tên `pho-stall` lúc khởi động, mà hai quầy cũng là nginx nên sẵn sàng gần như tức thì.

**Điều quan trọng nhất** không phải là gõ ít hơn. Mà là hệ thống giờ nằm trong một file, đưa lên Git, ai cũng dựng lại được y hệt, không cần nhớ gì.

---

## 10. Đoán kết quả

### 10.1. Gọi bằng gì?

```yaml
services:
  app:
    build: .
  database:
    image: mysql:8.4
    container_name: my-mysql
    ports:
      - "3307:3306"
```

Trong `app`, chuỗi kết nối nên trỏ tới đâu: `localhost:3307`, `database:3306` hay `mysql:3306`?

<details>
<summary><b>Xem đáp án</b></summary>

`database:3306`: tên **service** và cổng **trong**. (`my-mysql:3306` cũng gọi được vì là tên container, nhưng nên dùng tên service.) `mysql` chỉ là tên image, không gọi được.

</details>

### 10.2. Còn dữ liệu không?

```bash
docker compose up -d
# thêm vài góp ý
docker compose down
docker compose up -d
```

<details>
<summary><b>Xem đáp án</b></summary>

Còn, nếu `db` có gắn volume có tên. `down` chỉ xóa container và mạng. Phải `down -v` mới mất.

</details>

### 10.3. Sửa mật khẩu trong .env

Đã chạy được một thời gian, bạn đổi `DB_PASSWORD` trong `.env` rồi `docker compose up -d`. Ứng dụng có nối được không?

<details>
<summary><b>Xem đáp án</b></summary>

Không. `api` dùng mật khẩu mới, còn MySQL vẫn giữ mật khẩu cũ trong volume, vì nó chỉ đọc biến môi trường ở lần khởi tạo đầu tiên. Phải đổi mật khẩu bằng câu lệnh SQL, hoặc `down -v` làm lại từ đầu nếu dữ liệu không quan trọng.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | `yaml: ... did not find expected key` hay `mapping values are not allowed` | Sai thụt lề, hoặc thiếu dấu cách sau `:`. Chạy `docker compose config` |
| 2 | `no configuration file provided` | Đứng sai thư mục, không có `compose.yaml` |
| 3 | Ứng dụng chết ngay lúc đầu vì không nối được database | Thêm `healthcheck` và `condition: service_healthy` |
| 4 | Sửa code mà không thấy đổi | Thiếu `--build` |
| 5 | Ứng dụng gọi `localhost` để tới database | Dùng tên service |
| 6 | Volume có tên mà quên khai báo ở cuối file | Lỗi `undefined volume`. Thêm `volumes:` sát lề trái |
| 7 | Sửa `init.sql` không có tác dụng | Chỉ chạy khi volume trống. `down -v` rồi `up` lại |
| 8 | Đẩy `.env` lên GitHub | Thêm vào `.gitignore`, và đổi ngay mật khẩu đã lộ |
| 9 | Lỡ tay `down -v` | Mất dữ liệu. Tập thói quen chỉ gõ `down` |
| 10 | Gõ `docker-compose` báo không tìm thấy lệnh | Đó là bản cũ. Bản mới viết `docker compose`, có dấu cách |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Compose** mô tả cả hệ thống trong `compose.yaml`, chạy bằng `docker compose up -d`.
> - Mỗi container là một **service**. Compose tự tạo mạng, các service **gọi nhau bằng tên**.
> - Container chạy **chưa có nghĩa là** chương trình sẵn sàng. Dùng `healthcheck` cùng `depends_on: condition: service_healthy`.
> - Mật khẩu để trong `.env`, không đưa lên Git. Dùng `${TÊN:?lời nhắn}` để báo lỗi sớm.
> - Sửa code thì `up -d --build`.
> - `down` giữ dữ liệu, `down -v` thì **mất**.

**Khung file dùng cho phần lớn project:**

```yaml
services:
  app:
    build: .
    ports: ["8080:8080"]
    environment:
      DB_HOST: db
    depends_on:
      db:
        condition: service_healthy
  db:
    image: mysql:8.4
    volumes: ["db-data:/var/lib/mysql"]
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1"]
volumes:
  db-data:
```

**Trả lời phỏng vấn trong 30 giây:** *"Docker Compose giúp em khai báo nhiều container trong một file YAML và chạy bằng một lệnh. Compose tự tạo mạng nên các service gọi nhau bằng tên. Vì depends_on mặc định chỉ chờ container khởi động, em thêm healthcheck cho database và dùng điều kiện service_healthy để ứng dụng không chạy quá sớm. Mật khẩu em để trong file .env không đưa lên Git, dữ liệu để trong volume có tên."*

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** mỗi bài một thư mục riêng. Viết xong chạy `docker compose config` trước, rồi mới `up`.

### 13.1. Dễ: Dịch sang Compose

Chuyển lệnh sau thành `compose.yaml`:

```bash
docker run -d --name sql-lab -e MYSQL_ROOT_PASSWORD=secret \
  -p 127.0.0.1:3307:3306 -v sql-lab-data:/var/lib/mysql mysql:8.4
```

<details>
<summary><b>Gợi ý</b></summary>

Đi theo bảng ở mục 1.2, từng phần một. Volume có tên thì phải khai báo thêm ở cuối file.

</details>

<details>
<summary><b>Lời giải</b></summary>

```yaml
services:
  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: secret
    ports:
      - "127.0.0.1:3307:3306"
    volumes:
      - sql-lab-data:/var/lib/mysql

volumes:
  sql-lab-data:
```
```console
$ docker compose config --services
db
$ docker compose up -d
Volume sql-lab_sql-lab-data Created
Network sql-lab_default Created
Container sql-lab-db-1 Started
$ docker compose down -v
Container sql-lab-db-1 Removed
Volume sql-lab_sql-lab-data Removed
Network sql-lab_default Removed
```

Compose thêm tên thư mục vào trước tên volume, thành `sql-lab_sql-lab-data`. Nhờ vậy hai project có volume cùng tên cũng không đụng nhau.

</details>

### 13.2. Vừa: Tìm năm lỗi

File này có **năm** lỗi. Tìm và sửa:

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      DB_URL: jdbc:mysql://localhost:3307/shop
    depends_on:
      - db
  db:
    image:mysql:8.4
    ports:
      - "3307:3306"
    environment:
      MYSQL_ROOT_PASSWORD: 123456
    volumes:
      - db-data:/var/lib/mysql
```

<details>
<summary><b>Gợi ý</b></summary>

Soi: dấu cách sau dấu hai chấm, `localhost`, database đã sẵn sàng chưa, volume khai báo ở đâu, mật khẩu để ở đâu. Còn `shop` thì ai tạo ra?

</details>

<details>
<summary><b>Lời giải</b></summary>

| Lỗi | Sửa |
| :--- | :--- |
| `image:mysql:8.4` thiếu dấu cách | `image: mysql:8.4` |
| `localhost:3307` | `db:3306` |
| `depends_on` không chờ MySQL sẵn sàng | Thêm `healthcheck` và `condition: service_healthy` |
| Volume `db-data` chưa khai báo | Thêm `volumes: db-data:` ở cuối file |
| Chưa có database `shop` | Thêm `MYSQL_DATABASE: shop` |

Ngoài ra còn hai điểm nên cải thiện: mật khẩu viết thẳng trong file (đưa ra `.env`), và cổng 3307 mở cho mọi máy (thêm `127.0.0.1:`).

</details>

### 13.3. Khó: Chờ đúng cách

Viết `compose.yaml` có hai service: `db` (MySQL) và `seed`. `seed` dùng image `mysql:8.4`, chờ `db` khỏe rồi tạo bảng `done (id INT)`, xong thì tự dừng. Service thứ ba `check` chỉ được chạy **sau khi `seed` chạy xong thành công**, và in ra danh sách bảng.

<details>
<summary><b>Gợi ý</b></summary>

`depends_on` có ba điều kiện: `service_started`, `service_healthy`, và `service_completed_successfully`. Lệnh cần chạy viết ở `command:`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```yaml
services:
  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: shop
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-psecret"]
      interval: 3s
      retries: 20

  seed:
    image: mysql:8.4
    command: mysql -h db -uroot -psecret shop -e "CREATE TABLE done (id INT)"
    depends_on:
      db:
        condition: service_healthy

  check:
    image: mysql:8.4
    command: mysql -h db -uroot -psecret shop -e "SHOW TABLES"
    depends_on:
      seed:
        condition: service_completed_successfully
```
```console
$ docker compose up -d
Network wait_default Created
Container wait-db-1 Healthy
Container wait-seed-1 Started
Container wait-check-1 Started
```

```console
$ docker compose logs check
check-1  | Tables_in_shop
check-1  | done
$ docker compose ps -a --format "table {{.Service}}\t{{.Status}}"
SERVICE   STATUS
check     Exited (0) 2 seconds ago
db        Up 12 seconds (healthy)
seed      Exited (0) 2 seconds ago
```

`Exited (0)` là đúng ý: hai service đó chỉ làm một việc rồi nghỉ. Ngoài đời, cách này dùng để chạy cập nhật cấu trúc database trước khi bật ứng dụng.

</details>

---

## 14. Câu hỏi ôn tập

### Compose là gì

<details>
<summary><b>Câu 1:</b> Docker Compose giải quyết chuyện gì?</summary>

Mô tả nhiều container trong một file và chạy tất cả bằng một lệnh, thay cho nhiều lệnh `docker run` dài.

</details>

<details>
<summary><b>Câu 2:</b> Service trong Compose là gì?</summary>

Là một vai trong hệ thống, ví dụ `api` hay `db`. Mỗi service chạy thành một hoặc nhiều container.

</details>

<details>
<summary><b>Câu 3:</b> Tên file mặc định của Compose bản mới là gì?</summary>

`compose.yaml`. Tên cũ `docker-compose.yml` vẫn chạy được. Đứng ở thư mục có file đó thì các lệnh `docker compose` tự tìm thấy. File tên khác thì thêm `-f TÊN-FILE`.

</details>

<details>
<summary><b>Câu 4:</b> Có cần dòng <code>version: "3.8"</code> ở đầu file không?</summary>

Không. Đó là kiểu cũ, bản mới không dùng nữa. Để lại cũng không sao, chỉ hiện một dòng cảnh báo rằng nó đã lỗi thời và bị bỏ qua. Bài cũ trên mạng hầu hết đều còn dòng này.

</details>

<details>
<summary><b>Câu 5:</b> Trong YAML, thụt lề bằng gì?</summary>

Bằng dấu cách, thường là 2 dấu mỗi cấp. Không dùng phím Tab.

</details>

<details>
<summary><b>Câu 6:</b> Lệnh nào kiểm tra file compose có đúng không?</summary>

`docker compose config`. Nó in ra file sau khi đã thay biến và ghép mọi phần, sai thụt lề thì báo đúng dòng. Nên chạy trước khi `up`.

</details>

### Viết file

<details>
<summary><b>Câu 7:</b> <code>-p 8080:80</code> trong <code>docker run</code> viết thế nào trong Compose?</summary>

Trong service, thêm `ports:` với phần tử `- "8080:80"`. Nên đặt trong dấu nháy, vì YAML có thể hiểu nhầm một số cặp số có dấu hai chấm.

</details>

<details>
<summary><b>Câu 8:</b> <code>build: ./api</code> nghĩa là gì?</summary>

Build image từ Dockerfile nằm trong thư mục `api`, thay vì tải image có sẵn.

</details>

<details>
<summary><b>Câu 9:</b> Các service gọi nhau bằng gì, có phải tự tạo mạng không?</summary>

Gọi bằng tên service. Compose tự tạo một mạng chung cho cả project.

</details>

<details>
<summary><b>Câu 10:</b> Dùng volume có tên trong một service thì phải làm thêm gì?</summary>

Khai báo tên đó trong mục `volumes:` ở cuối file, sát lề trái.

</details>

<details>
<summary><b>Câu 11:</b> Service <code>db</code> không có <code>ports</code> thì <code>api</code> có gọi được không?</summary>

Được. Cùng mạng thì không cần mở cổng. `ports` chỉ dành cho bên ngoài.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao nên tạo tài khoản MySQL riêng cho ứng dụng thay vì dùng <code>root</code>?</summary>

Ứng dụng chỉ có đủ quyền cần dùng. Lỡ bị lộ thì thiệt hại ít hơn.

</details>

### Thứ tự khởi động

<details>
<summary><b>Câu 13:</b> Vì sao ứng dụng có thể chết dù database đã khởi động?</summary>

Container đã chạy nhưng MySQL bên trong chưa sẵn sàng nhận kết nối.

</details>

<details>
<summary><b>Câu 14:</b> <code>depends_on: [db]</code> viết gọn thì chờ tới khi nào?</summary>

Chỉ chờ container `db` được khởi động, không chờ chương trình bên trong sẵn sàng.

</details>

<details>
<summary><b>Câu 15:</b> Healthcheck là gì?</summary>

Là lệnh Docker chạy định kỳ trong container để biết chương trình có khỏe không.

</details>

<details>
<summary><b>Câu 16:</b> Làm sao để <code>api</code> chỉ chạy khi MySQL sẵn sàng?</summary>

Thêm `healthcheck` cho `db`, và `depends_on` với `condition: service_healthy` cho `api`.

</details>

<details>
<summary><b>Câu 17:</b> <code>service_completed_successfully</code> dùng khi nào?</summary>

Khi phải chờ một việc chạy xong rồi mới bật service khác, ví dụ cập nhật cấu trúc database.

</details>

### Cấu hình

<details>
<summary><b>Câu 18:</b> File <code>.env</code> cạnh <code>compose.yaml</code> dùng để làm gì?</summary>

Chứa giá trị để Compose thay vào chỗ `${TÊN}` trong file. Compose tự đọc, không cần khai báo gì. Nhớ thêm `.env` vào `.gitignore` vì nó chứa mật khẩu.

</details>

<details>
<summary><b>Câu 19:</b> <code>${API_PORT:-8080}</code> nghĩa là gì?</summary>

Dùng giá trị của `API_PORT`, nếu không có thì dùng 8080. Nhờ vậy ai tải về cũng chạy được ngay, còn người nào bị trùng cổng thì chỉ việc đặt `API_PORT` trong `.env`.

</details>

<details>
<summary><b>Câu 20:</b> <code>${DB_PASSWORD:?chua dat}</code> có tác dụng gì?</summary>

Thiếu biến này thì Compose báo lỗi kèm lời nhắn và không chạy.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao cần file <code>.env.example</code>?</summary>

Để người khác biết cần những biến nào, mà không lộ giá trị thật.

</details>

<details>
<summary><b>Câu 22:</b> <code>compose.override.yaml</code> hoạt động thế nào?</summary>

Compose tự ghép nó với `compose.yaml`. Hợp để thêm cấu hình riêng cho máy phát triển.

</details>

<details>
<summary><b>Câu 23:</b> <code>profiles</code> dùng để làm gì?</summary>

Để một service chỉ chạy khi được gọi tới, bình thường thì nằm yên.

</details>

### Dùng hằng ngày

<details>
<summary><b>Câu 24:</b> Sửa code xong phải chạy lệnh nào?</summary>

`docker compose up -d --build`. Chỉ gõ `up -d` thì Compose dùng lại image cũ và bạn không thấy thay đổi. Đây là lỗi ai cũng gặp ít nhất một lần.

</details>

<details>
<summary><b>Câu 25:</b> Đổi <code>compose.yaml</code> rồi <code>up -d</code> thì những container nào bị tạo lại?</summary>

Chỉ những service có thay đổi. Compose so cấu hình mới với cấu hình đang chạy. Volume không bị đụng tới, nên dữ liệu vẫn còn.

</details>

<details>
<summary><b>Câu 26:</b> <code>docker compose down</code> và <code>down -v</code> khác nhau thế nào?</summary>

`down` xóa container và mạng, giữ volume. `down -v` xóa cả volume, tức là mất dữ liệu.

</details>

<details>
<summary><b>Câu 27:</b> <code>docker compose stop</code> khác <code>down</code> ở điểm nào?</summary>

`stop` chỉ dừng, container còn đó. `down` xóa container và mạng.

</details>

<details>
<summary><b>Câu 28:</b> Xem log liên tục của riêng service <code>api</code> bằng lệnh nào?</summary>

`docker compose logs -f api`. Bỏ `-f` thì in một lần rồi thôi. Thêm `--tail 50` để chỉ xem 50 dòng cuối.

</details>

<details>
<summary><b>Câu 29:</b> Vào dòng lệnh bên trong service <code>db</code> bằng lệnh nào?</summary>

`docker compose exec db bash`. Dùng tên service, không phải tên container dài mà Compose tự đặt. Vào thẳng MySQL thì `docker compose exec db mysql -u root -p`.

</details>

<details>
<summary><b>Câu 30:</b> Đổi <code>DB_PASSWORD</code> trong <code>.env</code> khi volume đã có dữ liệu thì sao?</summary>

MySQL vẫn giữ mật khẩu cũ, nên ứng dụng dùng mật khẩu mới sẽ không nối được.

</details>

---

| [« Bài 5: Mạng giữa các container](./05-networks.md) | [Về đầu trang](#bài-6-chạy-nhiều-container-bằng-một-lệnh-docker-compose) | [Bài 7: Dự án hoàn chỉnh »](./07-full-stack-project.md) |
| :--- | :---: | ---: |
