# Bài 7: Dự án hoàn chỉnh từ A đến Z (Full-stack Project)

> **Docker · Bài 7**
>
> Sáu bài trước là sáu mảnh ghép. Bài này ghép chúng thành **một sản phẩm thật**: trang web, API Java chạy ba bản cùng lúc, và database được giấu kín. Bạn sẽ thử tắt đột ngột một bản API để xem khách có bị ảnh hưởng không. Làm xong, bạn có một dự án đủ để kể khi phỏng vấn.

**Sau bài này bạn sẽ nắm được:**

- [x] Dựng một hệ thống ba tầng: web, API, database
- [x] Dùng nginx làm cửa vào duy nhất, vừa trả trang web vừa chuyển tiếp API
- [x] Chạy nhiều bản API và chia khách cho chúng
- [x] Chuẩn bị project để người khác tải về là chạy được ngay
- [x] Áp dụng khuôn này cho Spring Boot và React của bạn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Dự án))
    Ba tầng
      web
      api
      db
    Kết nối
      Reverse proxy
      Hai mạng
    Đông khách
      Nhiều bản api
      Một bản hỏng
    Chia sẻ
      gitignore
      env example
      Bình tải về
    Áp dụng
      Spring Boot
      React
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đây là bài **làm**, không phải bài đọc. Dành một buổi, tự tạo từng file theo thứ tự.
> 2. Cứ thêm một tầng là **chạy thử ngay**, đừng viết hết rồi mới chạy.
> 3. Khi dạy, chia lớp thành ba nhóm: web, api, db. Mỗi nhóm giải thích service của mình cho hai nhóm còn lại.

> [!NOTE]
> **Kiến thức cần có trước:** đã làm xong ví dụ `pho-app` ở [bài 6](./06-docker-compose.md). Bài này viết tiếp trên thư mục đó.
>
> **Cách đọc khung lệnh:** dòng bắt đầu bằng `$` là lệnh bạn gõ (**không gõ dấu `$`**), các dòng còn lại là kết quả máy in ra. Dấu `...` là phần đã lược bớt.
>
> **Môi trường:** Docker Engine 29, Docker Compose v5.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vẽ trước khi viết](#1-vẽ-trước-khi-viết)
2. [Tầng web](#2-tầng-web)
3. [Ghép ba tầng](#3-ghép-ba-tầng)
4. [Đông khách: chạy nhiều bản API](#4-đông-khách-chạy-nhiều-bản-api)
5. [Để người khác tải về là chạy](#5-để-người-khác-tải-về-là-chạy)
6. [Áp dụng cho đồ án của bạn](#6-áp-dụng-cho-đồ-án-của-bạn)
7. [Kể dự án này khi phỏng vấn](#7-kể-dự-án-này-khi-phỏng-vấn)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán của An giờ lớn hẳn: có **lễ tân** đón khách ở cửa, **ba phục vụ** chạy bàn, và một **nhà kho** khóa kín phía sau.

- Khách chỉ nói chuyện với lễ tân.
- Lễ tân thấy phục vụ nào rảnh thì giao khách cho người đó.
- Chỉ phục vụ mới có chìa khóa nhà kho. Khách không biết nhà kho nằm ở đâu.

Trưa nọ một phục vụ xỉu vì mệt. Lễ tân chuyển khách cho hai người còn lại. Khách ăn xong ra về, **không ai biết có chuyện gì**.

![Khách gặp lễ tân, lễ tân chia khách cho ba phục vụ, chỉ phục vụ vào được nhà kho](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/07-story.png)

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Frontend** | Phần chạy trong trình duyệt, người dùng nhìn thấy | Thực đơn, bàn ghế |
| **Backend / API** | Phần xử lý phía sau, trả dữ liệu | Phục vụ |
| **Reverse proxy** | Người đứng cửa, chuyển yêu cầu vào đúng chỗ | Lễ tân |
| **Bản sao (replica)** | Nhiều container chạy cùng một service | Ba phục vụ làm cùng một việc |
| **Cân bằng tải** | Chia khách cho các bản sao | Thấy ai rảnh thì giao |
| **Không giữ trạng thái (stateless)** | Không cất gì riêng trong mình, ai làm cũng như nhau | Phục vụ ghi mọi thứ vào sổ chung |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Dựng và chạy được cả hệ thống |
| **Lần hai** | 4, 5, 6 | Chạy nhiều bản, chia sẻ project, áp dụng cho đồ án của mình |
| **Khi ôn phỏng vấn** | 7 | Trình bày dự án, trả lời câu hỏi thiết kế |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vẽ trước khi viết

### 1.1. Bức tranh

![Trình duyệt vào web ở cổng 8080, web chuyển /api cho ba bản api ở mạng front, api vào db ở mạng back](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/07-architecture.png)

| Service | Việc | Mở cổng ra ngoài? | Mạng |
| :--- | :--- | :---: | :--- |
| `web` | Trả trang HTML, chuyển `/api/` cho API | **Có**, 8080 | `front` |
| `api` | Đọc, ghi góp ý | Không | `front` và `back` |
| `db` | Lưu dữ liệu | Không | `back` |

### 1.2. Vì sao cần web đứng trước?

Có thể mở cổng cho cả `web` lẫn `api` rồi để trình duyệt gọi thẳng hai nơi. Nhưng có nginx đứng trước thì được ba điều:

- **Một địa chỉ duy nhất.** Trang web gọi `/api/feedback`, không cần biết API ở máy nào. Cũng không vướng lỗi **CORS** (trình duyệt chặn gọi sang địa chỉ khác).
- **Thêm bớt API tùy ý**, người dùng không hay biết.
- **Chỉ phải bảo vệ một cánh cửa.** Sau này thêm HTTPS cũng chỉ thêm ở đây.

### 1.3. Cây thư mục

```text
pho-app/
├── compose.yaml        # sửa lại ở mục 3
├── .env                # mật khẩu, không đưa lên Git
├── api/                # giữ nguyên từ bài 6
│   ├── App.java
│   └── Dockerfile
├── db/                 # giữ nguyên từ bài 6
│   └── init.sql
└── web/                # mới
    ├── Dockerfile
    ├── index.html
    └── nginx.conf
```

Nếu ở bài 6 bạn đã tạo `compose.override.yaml` thì hãy xóa nó đi, để không lẫn.

---

## 2. Tầng web

### 2.1. Trang HTML

File `web/index.html`: một ô nhập, một nút gửi, một danh sách.

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="utf-8">
  <title>Sổ góp ý</title>
</head>
<body>
  <h1>Sổ góp ý của tiệm phở</h1>
  <input id="message" placeholder="Bạn thấy quán thế nào?">
  <button onclick="send()">Gửi</button>
  <pre id="list"></pre>

  <script>
    async function load() {
      const res = await fetch('/api/feedback');           // gọi cùng địa chỉ với trang web
      document.getElementById('list').textContent = await res.text();
    }
    async function send() {
      const input = document.getElementById('message');
      await fetch('/api/feedback', { method: 'POST', body: input.value });
      input.value = '';
      load();
    }
    load();
  </script>
</body>
</html>
```

Chú ý `fetch('/api/feedback')`: **không có** `http://localhost:...`. Trình duyệt sẽ tự gọi về đúng địa chỉ đang mở trang web. Nhờ vậy code không phải sửa gì khi đưa lên máy chủ.

> [!WARNING]
> JavaScript trong trang chạy ở **trình duyệt của khách**, không chạy trong container. Viết `fetch('http://api:8080/...')` là sai, vì máy của khách không biết `api` là ai. Tên service chỉ dùng được **giữa các container**.

### 2.2. Cấu hình nginx

File `web/nginx.conf`:

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;                 # trang web tĩnh

    location /api/ {
        proxy_pass http://api:8080;             # còn lại chuyển cho service api
    }
}
```

Hai việc: đường dẫn bắt đầu bằng `/api/` thì chuyển cho `api`, còn lại thì trả file trong thư mục.

### 2.3. Dockerfile

```dockerfile
FROM nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/index.html
```

Khác với lúc luyện tập, ở đây ta **chép** file vào image chứ không dùng `-v`. Image có đủ mọi thứ thì mang đi đâu cũng chạy.

---

## 3. Ghép ba tầng

### 3.1. compose.yaml

```yaml
services:
  web:
    build: ./web
    ports:
      - "${WEB_PORT:-8080}:80"                  # cánh cửa duy nhất ra ngoài
    depends_on:
      api:
        condition: service_healthy
    networks: [front]

  api:
    build: ./api
    environment:
      DB_URL: jdbc:mariadb://db:3306/pho?allowPublicKeyRetrieval=true
      DB_USER: app
      DB_PASSWORD: ${DB_PASSWORD:?chua dat DB_PASSWORD}
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 3s
      timeout: 3s
      retries: 10
    networks: [front, back]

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
    networks: [back]

networks:
  front:
  back:
    internal: true

volumes:
  db-data:
```

File `.env`:

```text
DB_PASSWORD=secret
DB_ROOT_PASSWORD=root-secret
WEB_PORT=8080
```

Những điểm mới so với bài 6:

- `api` **không còn** `ports`. Khách phải đi qua `web`.
- `api` có `healthcheck` gọi vào `/health` của chính nó. Ở đây `localhost` là đúng, vì lệnh chạy **bên trong** container `api`.
- `web` chờ `api` khỏe, `api` chờ `db` khỏe. Cả dây chuyền bật lên đúng thứ tự.
- Hai mạng `front` và `back`, `back` không ra được Internet.

### 3.2. Chạy

```console
$ docker compose up -d --build
Image pho-app-api Built
Image pho-app-web Built
Volume pho-app_db-data Created
Network pho-app_back Created
Network pho-app_front Created
Container pho-app-db-1 Healthy
Container pho-app-api-1 Healthy
Container pho-app-web-1 Started
$ docker compose ps --format "table {{.Service}}\t{{.Status}}\t{{.Ports}}"
SERVICE   STATUS                    PORTS
api       Up 3 seconds (healthy)    8080/tcp
db        Up 13 seconds (healthy)   3306/tcp, 33060/tcp
web       Up Less than a second     0.0.0.0:8080->80/tcp
```

Cột `PORTS` cho thấy chỉ `web` có mũi tên `->`, tức là chỉ nó mở ra ngoài. Mở trình duyệt vào **http://localhost:8080**, gửi thử vài góp ý:

![Trang sổ góp ý chạy thật trên trình duyệt, có ô nhập, nút gửi và danh sách góp ý](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/07-screenshot.png)

### 3.3. Kiểm tra từng tầng

Khi hệ thống nhiều tầng bị lỗi, đừng nhìn vào trang web rồi đoán. Đi **từ trong ra ngoài**, tầng nào hỏng thì dừng ở đó:

```console
$ docker compose exec db mysqladmin ping -h 127.0.0.1 -uapp -psecret
mysqld is alive
$ docker compose exec api curl -s localhost:8080/health
ok
$ docker compose exec web curl -s http://api:8080/health
ok
$ curl -s localhost:8080/api/feedback
served by cfa8e20caad1
1. Phở ngon, nước trong
```

1. Database còn sống không?
2. API tự gọi mình được không? (Nó gọi luôn vào database.)
3. Từ `web` gọi sang `api` được không?
4. Từ ngoài vào được không?

Kiểm tra luôn chuyện bảo vệ: từ `web` có chạm tới được `db` không?

```console
$ docker compose exec web getent hosts db || echo "web khong thay db"
web khong thay db
```

---

## 4. Đông khách: chạy nhiều bản API

### 4.1. Từ một thành ba

```console
$ docker compose up -d --scale api=3
Container pho-app-web-1 Running
Container pho-app-db-1 Healthy
Container pho-app-api-1 Healthy
Container pho-app-api-2 Healthy
Container pho-app-api-3 Healthy
```
```console
$ docker compose restart web
Container pho-app-web-1 Started
```

```console
$ for i in 1 2 3 4 5 6; do curl -s localhost:8080/api/feedback | head -1; done
served by 5a36ccd23245
served by 5a36ccd23245
served by cfa8e20caad1
served by 47575f8bb622
served by 5a36ccd23245
served by cfa8e20caad1
```

(`for i in ...` là cách lặp lại một lệnh trong Linux và Mac. Trên Windows, cứ tải lại trang vài lần và nhìn dòng `served by`.)

Mã sau `served by` là tên container đã trả lời. Khách được chia cho nhiều bản khác nhau.

**Vì sao phải `restart web`?** nginx tra tên `api` ra địa chỉ **một lần lúc khởi động**. Thêm bản mới thì phải cho nó tra lại.

**Vì sao `api` nhân bản được dễ vậy?** Vì ba lý do, nhớ để thiết kế ứng dụng của bạn:

1. Nó **không cất gì riêng** trong container. Mọi góp ý nằm ở `db`.
2. Nó **không có** `container_name` cố định, nên không trùng tên.
3. Nó **không mở cổng ra ngoài**, nên không tranh nhau cổng.

> Ứng dụng lưu phiên đăng nhập trong bộ nhớ, hay lưu ảnh tải lên vào ổ đĩa của container, thì **chưa** nhân bản được. Phải đưa phần đó ra chỗ chung như Redis hoặc kho lưu file.

### 4.2. Tắt đột ngột một bản

Trong lúc khách đang dùng, cho một bản "xỉu":

```console
$ docker kill pho-app-api-2
pho-app-api-2
$ for i in 1 2 3 4 5 6; do curl -s -o /dev/null -w "%{http_code} " localhost:8080/api/feedback; done; echo
200 200 200 200 200 200
$ docker compose ps -a --format "table {{.Name}}\t{{.Status}}"
NAME            STATUS
pho-app-api-1   Up About a minute (healthy)
pho-app-api-2   Exited (137) About a minute ago
pho-app-api-3   Up About a minute (healthy)
pho-app-db-1    Up About a minute (healthy)
pho-app-web-1   Up About a minute
```

![Một trong ba bản api bị tắt, nginx chuyển khách sang hai bản còn lại, mọi yêu cầu vẫn thành công](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/07-kill-one.png)

Sáu lần gọi đều `200`. nginx gọi thử bản đã chết, thấy không được thì chuyển ngay sang bản khác. Gọi lại hai bản cho đủ:

```console
$ docker compose up -d --scale api=3
Container pho-app-web-1 Running
Container pho-app-db-1 Healthy
Container pho-app-api-1 Healthy
Container pho-app-api-2 Healthy
Container pho-app-api-3 Healthy
```

> **Giới hạn cần nói thật:** tất cả vẫn nằm trên **một máy**. Máy đó hỏng thì cả ba bản cùng chết. `web` và `db` cũng chỉ có một bản. Đây là chống lỗi ở mức **container**, chưa phải ở mức **máy chủ**.

---

## 5. Để người khác tải về là chạy

### 5.1. Những file nên có

File `.gitignore`:

```text
.env
backup/
```

File `.env.example`, đưa lên Git thay cho `.env`:

```text
DB_PASSWORD=
DB_ROOT_PASSWORD=
WEB_PORT=8080
```

Thêm `.dockerignore` cho mỗi thư mục có Dockerfile như đã học ở [bài 3](./03-images-and-dockerfile.md#5-build-context-và-dockerignore).

### 5.2. Đóng vai Bình

Bình vừa tải project về một thư mục khác, máy chỉ có Docker, **không có** Java, MySQL hay nginx:

```console
$ docker compose up -d
error while interpolating services.api.environment.DB_PASSWORD: required variable DB_PASSWORD is missing a value: chua dat DB_PASSWORD
error while interpolating services.db.environment.MYSQL_ROOT_PASSWORD: required variable DB_ROOT_PASSWORD is missing a value: chua dat DB_ROOT_PASSWORD
```

Thiếu `.env`, báo lỗi rõ ràng. Bình làm theo hướng dẫn: chép file mẫu, điền mật khẩu, chọn cổng 8090 vì cổng 8080 đang bận:

```bash
cp .env.example .env      # rồi mở .env điền giá trị
```

```console
$ docker compose up -d
Volume binh-pho-app_db-data Created
Network binh-pho-app_back Created
Network binh-pho-app_front Created
Container binh-pho-app-db-1 Healthy
Container binh-pho-app-api-1 Healthy
Container binh-pho-app-web-1 Started
```

```console
$ curl -s localhost:8090/api/feedback
served by 4fbe89a62bc3
1. Phở ngon, nước trong
```

Chạy ngay. Hai project đứng cạnh nhau trên một máy mà không đụng nhau, vì tên thư mục khác nên container, mạng, volume đều khác tên.

---

## 6. Áp dụng cho đồ án của bạn

> **Lưu ý:** các mẫu trong mục 6 là khuôn tham khảo cho Spring Boot và React, **chưa được chạy kiểm tra** kèm bài học như các ví dụ khác. Hãy chỉnh theo project của bạn.

### 6.1. Backend Spring Boot

Thay thư mục `api` bằng project của bạn, dùng Dockerfile ở [bài 3, mục 11](./03-images-and-dockerfile.md#11-áp-dụng-cho-spring-boot). Trong `application.properties`, đọc cấu hình từ biến môi trường:

```properties
spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/pho}
spring.datasource.username=${DB_USER:root}
spring.datasource.password=${DB_PASSWORD:}
```

Phần sau dấu `:` là giá trị dùng khi **không có** biến môi trường. Nhờ vậy, chạy từ IntelliJ vẫn được mà không phải sửa gì. Trong `compose.yaml`:

```yaml
  api:
    build: ./api
    environment:
      DB_URL: jdbc:mysql://db:3306/pho
      DB_USER: app
      DB_PASSWORD: ${DB_PASSWORD}
```

Phần `healthcheck` thì thêm thư viện `spring-boot-starter-actuator` rồi gọi vào `/actuator/health`. Image phải có `curl` thì lệnh kiểm tra mới chạy được.

### 6.2. Frontend React

React cũng cần hai giai đoạn: Node để build ra file tĩnh, rồi nginx để phục vụ.

```dockerfile
FROM node:22 AS build
WORKDIR /src
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /src/dist /usr/share/nginx/html
```

(Vite xuất ra thư mục `dist`, Create React App xuất ra `build`.) Trong `nginx.conf` thêm một dòng để tải lại trang ở đường dẫn con không bị lỗi 404:

```nginx
location / { try_files $uri /index.html; }
```

Vì sao cần dòng `try_files`? Khách mở `/menu` rồi nhấn F5 thì trình duyệt hỏi nginx một file tên là `menu`, mà không có file nào như vậy: đường dẫn đó do React tự vẽ ra. Dòng này dặn nginx: không tìm thấy file thì cứ đưa `index.html`, React sẽ nhìn địa chỉ rồi tự hiện đúng trang.

### 6.3. Lúc đang viết code

Không ai muốn build lại image mỗi lần sửa một dòng. Cách nhiều người dùng: **chỉ chạy database bằng Docker**, còn code thì chạy từ IntelliJ hay VS Code như bình thường.

```bash
docker compose up -d db
```

Nhớ mở cổng `127.0.0.1:3307:3306` cho `db` trong `compose.override.yaml`, và cho `db` vào thêm mạng `front`, vì mạng `internal` không mở cổng ra ngoài được. Xong tính năng thì `docker compose up -d --build` để kiểm tra lại toàn bộ.

---

## 7. Kể dự án này khi phỏng vấn

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đừng liệt kê công nghệ. Hãy kể theo **vấn đề, cách làm, kết quả**:

> *"Nhóm em mất nhiều thời gian vì mỗi bạn cài một phiên bản MySQL. Em đóng gói cả hệ thống bằng Docker Compose gồm nginx, API Java và MySQL. Giờ thành viên mới chỉ cần chép file .env rồi gõ một lệnh. API không giữ trạng thái nên em chạy được ba bản sau nginx, và khi thử tắt một bản thì hệ thống vẫn phục vụ bình thường."*

**Những câu hỏi thường được hỏi tiếp:**

| Câu hỏi | Ý chính để trả lời |
| :--- | :--- |
| Vì sao database không mở cổng? | Chỉ API cần tới nó. Càng ít đường vào càng an toàn |
| API chết thì sao? | nginx chuyển sang bản khác. Thêm `restart` để nó tự sống lại (bài 8) |
| Database chết thì sao? | Hệ thống ngừng ghi được. Cần sao lưu, và ở quy mô lớn cần bản dự phòng |
| Vì sao không gộp tất cả vào một container? | Không nhân bản riêng từng phần được, khó xem log, cập nhật một thứ là phải tắt cả ba |
| Đông hơn nữa thì sao? | Nhiều máy chủ, dùng công cụ điều phối như Kubernetes |

---

## 8. Đoán kết quả

### 8.1. Gọi từ đâu?

Trong `index.html`, đổi thành `fetch('http://api:8080/api/feedback')`. Trang web có chạy không?

<details>
<summary><b>Xem đáp án</b></summary>

Không. Đoạn JavaScript chạy trong **trình duyệt trên máy khách**, nơi không ai biết `api` là gì. Tên service chỉ dùng được giữa các container. Phải viết `/api/feedback` để đi qua nginx.

</details>

### 8.2. Thêm cổng rồi nhân bản

Bạn thêm `ports: - "8081:8080"` vào `api`, rồi chạy `docker compose up -d --scale api=3`. Chuyện gì xảy ra?

<details>
<summary><b>Xem đáp án</b></summary>

Chỉ một bản chạy được, các bản còn lại báo `port is already allocated`: ba container cùng đòi cổng 8081 của máy. Service cần nhân bản thì không mở cổng cố định.

</details>

### 8.3. Ghi file vào container

API được sửa để lưu góp ý vào file `/app/data.txt` thay vì database, và đang chạy ba bản. Khách gửi góp ý rồi tải lại trang thì thấy gì?

<details>
<summary><b>Xem đáp án</b></summary>

Lúc thấy lúc không. Mỗi bản có file riêng, tải trang trúng bản nào thì thấy góp ý của bản đó. Tạo lại container là mất hết. Dữ liệu chung phải để ở chỗ chung.

</details>

---

## 9. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | nginx báo `host not found in upstream "api"` | `api` chưa chạy, hoặc khác mạng. Thêm `depends_on`, xem lại `networks` |
| 2 | Trang web hiện nhưng gọi API ra `502 Bad Gateway` | nginx không gọi được `api`: nó đã chết, hoặc sai cổng. Xem `docker compose logs api` |
| 3 | Lỗi CORS trên trình duyệt | Trang web đang gọi sang địa chỉ khác. Cho đi qua nginx bằng đường dẫn `/api/` |
| 4 | Tăng số bản mà khách vẫn dồn vào một bản | nginx còn nhớ địa chỉ cũ. `docker compose restart web` |
| 5 | Sửa `index.html` mà trang không đổi | File nằm trong image. `up -d --build`, rồi tải lại trang bằng `Ctrl + F5` |
| 6 | `--scale` báo trùng tên | Bỏ `container_name` trong service đó |
| 7 | Đăng nhập xong lúc được lúc không khi chạy nhiều bản | Phiên đăng nhập nằm trong bộ nhớ từng bản. Đưa ra Redis, hoặc dùng token |
| 8 | Mạng `internal` mà vẫn khai báo `ports` | Cổng không vào được. Cho service vào thêm một mạng thường |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Hệ thống ba tầng: **web** ở cửa, **api** ở giữa, **db** giấu kín.
> - nginx vừa trả trang web vừa chuyển `/api/` vào trong: một địa chỉ, không vướng CORS.
> - JavaScript chạy ở **trình duyệt**, không gọi được tên service.
> - Service **không giữ trạng thái** thì nhân bản được bằng `--scale`.
> - Tìm lỗi nhiều tầng: đi **từ trong ra ngoài**.
> - Project tốt là project người khác chép `.env.example`, gõ **một lệnh** là chạy.

**Trả lời phỏng vấn trong 30 giây:** *"Em tách hệ thống thành ba service trong Docker Compose. nginx là cửa vào duy nhất, trả file tĩnh và chuyển tiếp API. API không giữ trạng thái nên em nhân bản được, nginx chia tải và bỏ qua bản bị hỏng. Database nằm ở mạng nội bộ, chỉ API tới được. Cấu hình để trong biến môi trường, nên cùng một image chạy được ở mọi môi trường."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** làm tiếp trên `pho-app`. Trước mỗi bài hãy lưu lại bằng Git, hỏng thì quay lại được.

### 11.1. Dễ: Đổi giao diện

Đổi tiêu đề trang thành "Sổ góp ý của " kèm tên bạn, rồi cập nhật lên hệ thống **đang chạy** mà không động tới `api` và `db`.

<details>
<summary><b>Gợi ý</b></summary>

File nằm trong image `web`, nên phải build lại. Có cách chỉ `up` một service.

</details>

<details>
<summary><b>Lời giải</b></summary>

Sửa dòng `<h1>` trong `web/index.html`, rồi:

```bash
docker compose up -d --build web
```

Chỉ `web` được build và tạo lại. Trang chưa đổi thì tải lại bằng `Ctrl + F5`, vì trình duyệt có thể đang dùng bản đã lưu.

</details>

### 11.2. Vừa: Trang bảo trì

Khi mọi bản `api` đều tắt, khách thấy trang `502 Bad Gateway` rất khó hiểu. Hãy sửa để `/api/` trả về dòng `He thong dang bao tri` khi không gọi được API.

<details>
<summary><b>Gợi ý</b></summary>

nginx có `error_page 502 504 = @ten;` để chuyển sang một `location` đặt tên, trong đó dùng `return`.

</details>

<details>
<summary><b>Lời giải</b></summary>

File `web/nginx.conf`:

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;

    location /api/ {
        proxy_pass http://api:8080;
        error_page 502 504 = @maintenance;
    }
    location @maintenance {
        default_type text/plain;
        return 503 "He thong dang bao tri\n";
    }
}
```

```console
$ docker compose stop api
Container pho-app-api-1 Stopped
$ curl -s localhost:8080/api/feedback
He thong dang bao tri
$ docker compose start api
Container pho-app-db-1 Healthy
Container pho-app-api-1 Started
```

```console
$ curl -s localhost:8080/api/feedback
served by 8d612910ee14
1. Phở ngon, nước trong
```

Mã `503` nghĩa là "tạm thời không phục vụ được", đúng hơn là trả `200`: các công cụ theo dõi nhìn vào mã này để biết đang có chuyện.

</details>

### 11.3. Khó: Container đếm góp ý

Khách muốn biết trang đã có bao nhiêu góp ý mà không phải đọc cả danh sách. Không sửa code Java, hãy thêm một service `stats` cứ 5 giây đếm số góp ý trong MySQL và ghi ra file, để xem được ở địa chỉ `/stats/stats.txt`.

<details>
<summary><b>Gợi ý</b></summary>

`stats` dùng image `mysql:8.4` và một vòng lặp `while true`. Hai container chia sẻ file cho nhau bằng gì? Nhớ lại bài 4. `stats` cần đứng ở mạng nào?

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào `compose.yaml` bằng file `compose.override.yaml`:

```yaml
services:
  stats:
    image: mysql:8.4
    entrypoint: ["bash", "-c"]
    command:
      - |
        while true; do
          mysql -h db -uapp -p$$MYSQL_PASSWORD -N pho \
            -e "SELECT CONCAT('So gop y: ', COUNT(*)) FROM feedback" > /out/stats.txt
          sleep 5
        done
    environment:
      MYSQL_PASSWORD: ${DB_PASSWORD}
    volumes:
      - stats:/out
    depends_on:
      db:
        condition: service_healthy
    networks: [back]

  web:
    volumes:
      - stats:/usr/share/nginx/html/stats:ro

volumes:
  stats:
```
```console
$ docker compose up -d
Volume pho-app_stats Created
Container pho-app-web-1 Recreated
Container pho-app-db-1 Healthy
Container pho-app-api-1 Healthy
Container pho-app-stats-1 Started
Container pho-app-web-1 Started
```

```console
$ curl -s localhost:8080/stats/stats.txt
So gop y: 1
$ curl -s -X POST -d "Ngon" localhost:8080/api/feedback
saved
```

```console
$ curl -s localhost:8080/stats/stats.txt
So gop y: 2
```

- Hai container chia sẻ file qua **volume** `stats`. `stats` ghi, `web` chỉ đọc.
- `stats` chỉ ở mạng `back`, không cần gặp khách.
- `$$MYSQL_PASSWORD` có **hai** dấu `$`: để Compose không thay, mà để `bash` trong container tự đọc.
- Volume gắn vào thư mục con `stats`, vì gắn thẳng vào thư mục gốc sẽ ảnh hưởng `index.html`.

Kiểu container chạy kèm để làm việc phụ thế này gọi là **sidecar**.

</details>

---

## 12. Câu hỏi ôn tập

### Kiến trúc

<details>
<summary><b>Câu 1:</b> Hệ thống ba tầng trong bài gồm những gì?</summary>

`web` (nginx, trang HTML), `api` (Java) và `db` (MySQL). Mỗi tầng một container, một việc. Đây cũng là hình dạng của hầu hết đồ án web: giao diện, API, database.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao chỉ <code>web</code> mở cổng ra ngoài?</summary>

Để chỉ có một cánh cửa phải bảo vệ. `api` và `db` chỉ được gọi từ bên trong.

</details>

<details>
<summary><b>Câu 3:</b> nginx trong bài làm hai việc gì?</summary>

Trả các file tĩnh của trang web, và chuyển tiếp các yêu cầu `/api/` cho service `api`.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao đi qua nginx thì không bị lỗi CORS?</summary>

Trang web và API có cùng một địa chỉ trong mắt trình duyệt, nên không phải là gọi sang nơi khác.

</details>

<details>
<summary><b>Câu 5:</b> <code>api</code> đứng ở cả hai mạng để làm gì?</summary>

Nhận khách từ `web` ở mạng `front`, và nói chuyện với `db` ở mạng `back`.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao không gộp nginx, Java và MySQL vào một container?</summary>

Không nhân bản riêng từng phần được, khó xem log, và cập nhật một thứ phải tắt tất cả.

</details>

### Trình duyệt và API

<details>
<summary><b>Câu 7:</b> JavaScript trong trang web chạy ở đâu?</summary>

Trong trình duyệt trên máy của khách, không phải trong container.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao <code>fetch('http://api:8080/...')</code> không chạy?</summary>

Máy của khách không biết tên `api`. Tên service chỉ có nghĩa giữa các container.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao nên viết <code>fetch('/api/feedback')</code> không kèm địa chỉ máy chủ?</summary>

Trình duyệt tự gọi về nơi đang mở trang, nên không phải sửa code khi đổi máy chủ.

</details>

<details>
<summary><b>Câu 10:</b> Trang web hiện nhưng API trả <code>502 Bad Gateway</code> nghĩa là gì?</summary>

nginx còn sống nhưng không gọi được `api`: nó đã tắt, sai tên hoặc sai cổng.

</details>

### Nhân bản

<details>
<summary><b>Câu 11:</b> Lệnh nào chạy ba bản của service <code>api</code>?</summary>

`docker compose up -d --scale api=3`. Compose tạo ra `api-1`, `api-2`, `api-3`. Gõ lại với `--scale api=1` là thu về một bản.

</details>

<details>
<summary><b>Câu 12:</b> Service không giữ trạng thái (stateless) là gì?</summary>

Là service không cất dữ liệu riêng trong mình, nên bản nào trả lời cũng như nhau.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao service có <code>ports: "8081:8080"</code> không nhân bản được?</summary>

Các bản cùng tranh một cổng của máy. Bản thứ hai bật lên sẽ báo `port is already allocated`. Cách chữa: bỏ `ports`, để nginx đứng ở cửa và chia việc.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao service có <code>container_name</code> không nhân bản được?</summary>

Mỗi tên container chỉ dùng được một lần. Bỏ dòng đó đi thì Compose tự đặt tên có đánh số.

</details>

<details>
<summary><b>Câu 15:</b> Tăng số bản <code>api</code> xong, vì sao phải khởi động lại nginx trong bài này?</summary>

nginx chỉ tra tên `api` ra địa chỉ lúc khởi động, nên chưa biết các bản mới.

</details>

<details>
<summary><b>Câu 16:</b> Một bản <code>api</code> bị tắt đột ngột thì khách có bị lỗi không?</summary>

Trong thí nghiệm của bài thì không. nginx gọi không được sẽ chuyển sang bản khác.

</details>

<details>
<summary><b>Câu 17:</b> Lưu ảnh người dùng vào ổ đĩa của container thì gặp chuyện gì khi có nhiều bản?</summary>

Mỗi bản có ảnh riêng, lúc thấy lúc không, và mất khi tạo lại container.

</details>

<details>
<summary><b>Câu 18:</b> Chạy ba bản trên một máy có chống được chuyện hỏng máy không?</summary>

Không. Máy hỏng thì cả ba cùng chết. Phải có nhiều máy. Nhân bản trên một máy chỉ giúp chịu tải tốt hơn và không bị gián đoạn khi một bản chết.

</details>

### Kiểm tra và tìm lỗi

<details>
<summary><b>Câu 19:</b> Hệ thống nhiều tầng bị lỗi thì kiểm tra theo hướng nào?</summary>

Từ trong ra ngoài: database, API, từ web sang API, rồi từ ngoài vào.

</details>

<details>
<summary><b>Câu 20:</b> Healthcheck của <code>api</code> gọi <code>http://localhost:8080/health</code>, vì sao dùng <code>localhost</code> ở đây lại đúng?</summary>

Lệnh kiểm tra chạy bên trong chính container `api`. `localhost` lúc này đúng là máy cần hỏi. Cũng vì vậy mà image phải có sẵn công cụ để gọi, như `curl` hay `wget`.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao <code>web</code> chờ <code>api</code> khỏe, <code>api</code> chờ <code>db</code> khỏe?</summary>

Để cả hệ thống bật đúng thứ tự, tầng sau sẵn sàng rồi tầng trước mới nhận khách.

</details>

<details>
<summary><b>Câu 22:</b> Kiểm tra <code>web</code> không chạm được <code>db</code> bằng cách nào?</summary>

Từ trong `web` tra tên `db`, ví dụ `docker compose exec web getent hosts db`, và thấy không ra gì.

</details>

<details>
<summary><b>Câu 23:</b> nginx báo <code>host not found in upstream</code> do đâu?</summary>

Lúc khởi động nó không tra được tên service: service chưa chạy hoặc khác mạng.

</details>

### Chia sẻ và áp dụng

<details>
<summary><b>Câu 24:</b> Vì sao chép file vào image thay vì dùng bind mount khi phát hành?</summary>

Để image có đủ mọi thứ, mang đi máy nào cũng chạy, không phụ thuộc file trên máy bạn.

</details>

<details>
<summary><b>Câu 25:</b> File nào không được đưa lên Git, file nào thay thế nó?</summary>

`.env` không đưa lên. Đưa `.env.example` có tên biến nhưng không có giá trị thật.

</details>

<details>
<summary><b>Câu 26:</b> Hai bản của cùng một project trên một máy có đụng nhau không?</summary>

Không, nếu ở hai thư mục khác tên và dùng hai cổng khác nhau.

</details>

<details>
<summary><b>Câu 27:</b> <code>${DB_URL:jdbc:mysql://localhost:3306/pho}</code> trong Spring Boot nghĩa là gì?</summary>

Lấy biến môi trường `DB_URL`. Không có thì dùng địa chỉ sau dấu hai chấm.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao Dockerfile của React cũng có hai giai đoạn?</summary>

Node chỉ cần để build ra file tĩnh. Lúc chạy chỉ cần nginx phục vụ các file đó.

</details>

<details>
<summary><b>Câu 29:</b> Lúc đang viết code, vì sao nhiều người chỉ chạy database bằng Docker?</summary>

Để chạy code từ IDE cho nhanh, không phải build lại image mỗi lần sửa.

</details>

<details>
<summary><b>Câu 30:</b> Sidecar là gì?</summary>

Là container chạy kèm để làm việc phụ cho hệ thống, ví dụ thu thập số liệu hay sao lưu.

</details>

---

| [« Bài 6: Docker Compose](./06-docker-compose.md) | [Về đầu trang](#bài-7-dự-án-hoàn-chỉnh-từ-a-đến-z-full-stack-project) | [Bài 8: Vận hành và tìm lỗi »](./08-production-and-troubleshooting.md) |
| :--- | :---: | ---: |
