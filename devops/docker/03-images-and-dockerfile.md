# Bài 3: Image và Dockerfile (Images and Dockerfile)

> **Docker · Bài 3**
>
> Hai bài trước bạn dùng image của người khác. Bài này bạn **tự làm image** cho chương trình của mình: viết một file tên là `Dockerfile`, chạy một lệnh, và có một gói mang đi đâu cũng chạy được. Đây là kỹ năng Docker mà nhà tuyển dụng hỏi nhiều nhất.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích image gồm nhiều lớp (layer) xếp chồng, và vì sao điều đó có lợi
- [x] Viết Dockerfile cho một ứng dụng Java từ con số không
- [x] Sắp xếp Dockerfile để build nhanh nhờ cache
- [x] Làm image nhỏ hơn bằng multi-stage build
- [x] Tránh hai lỗi bảo mật hay gặp, và đẩy image lên Docker Hub

**Bản đồ bài học:**

```mermaid
mindmap
  root((Image))
    Bên trong
      Các lớp
      Tag
    Dockerfile
      FROM
      WORKDIR
      COPY
      RUN
      CMD
    Build tốt
      dockerignore
      Cache
      Multi-stage
    An toàn
      Không dùng root
      Không để lộ mật khẩu
    Chia sẻ
      tag
      push
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Tạo một thư mục trống, chép từng file trong bài vào và build thật. Đọc Dockerfile mà không build thì sẽ quên ngay.
> 2. Khi dạy phần cache, cho lớp **đoán trước**: sửa file này thì bước nào phải làm lại? Rồi build để kiểm tra.
> 3. Mỗi dòng trong Dockerfile, hãy đọc to thành một câu tiếng Việt: "bắt đầu từ Java 21, đứng ở thư mục `/app`, chép file vào..."

> [!NOTE]
> **Kiến thức cần có trước:** chạy, xem log và xóa được container ([bài 2](./02-containers.md)). Đọc được một chương trình Java ngắn.
>
> **Cách đọc khung lệnh:** dòng bắt đầu bằng `$` là lệnh bạn gõ (**không gõ dấu `$`**), các dòng còn lại là kết quả máy in ra. Dấu `...` là phần đã lược bớt.
>
> **Môi trường:** Docker Engine 29. Dung lượng và thời gian trên máy bạn sẽ khác: các image nền dùng để đo trong bài được dựng lại từ gói phần mềm của Ubuntu, không phải bản tải từ Docker Hub. Hãy so sánh **chênh lệch** giữa các cách làm, đừng so từng con số.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Image đầu tiên của bạn](#1-image-đầu-tiên-của-bạn)
2. [Image gồm nhiều lớp](#2-image-gồm-nhiều-lớp)
3. [Đóng gói một ứng dụng Java](#3-đóng-gói-một-ứng-dụng-java)
4. [Các lệnh trong Dockerfile](#4-các-lệnh-trong-dockerfile)
5. [Build context và .dockerignore](#5-build-context-và-dockerignore)
6. [Cache: build lần sau nhanh hơn](#6-cache-build-lần-sau-nhanh-hơn)
7. [CMD và ENTRYPOINT](#7-cmd-và-entrypoint)
8. [Multi-stage: image nhỏ hơn](#8-multi-stage-image-nhỏ-hơn)
9. [Hai lỗi bảo mật hay gặp](#9-hai-lỗi-bảo-mật-hay-gặp)
10. [Tag và đẩy lên Docker Hub](#10-tag-và-đẩy-lên-docker-hub)
11. [Áp dụng cho Spring Boot](#11-áp-dụng-cho-spring-boot)
12. [Đoán kết quả](#12-đoán-kết-quả)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Xe phở của An nổi tiếng, nhiều người muốn mua mẫu xe để tự bán. An phải viết một **bản hướng dẫn đóng xe** để xưởng nào làm cũng ra đúng một chiếc:

1. Lấy khung xe tiêu chuẩn có sẵn bếp.
2. Đứng ở khoang bếp.
3. Đặt nồi, bát, gia vị vào.
4. Lắp ráp.
5. Khi mở cửa bán thì bật bếp nước dùng.

![Bản hướng dẫn đóng xe đi vào xưởng, ra một mẫu xe, từ mẫu đó làm ra nhiều chiếc xe giống nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/03-story.png)

Bản hướng dẫn đó là **Dockerfile**. Xưởng là lệnh `docker build`. Mẫu xe là **image**. Mỗi chiếc xe đem ra phố bán là một **container**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Dockerfile** | File chữ ghi từng bước đóng gói image | Bản hướng dẫn đóng xe |
| **Build** | Làm theo Dockerfile để ra image | Đóng xe trong xưởng |
| **Lớp (layer)** | Phần thay đổi do một bước tạo ra | Một tấm phim trong suốt đặt chồng lên |
| **Image nền (base image)** | Image có sẵn mà mình xây tiếp lên | Khung xe tiêu chuẩn |
| **Build context** | Thư mục gửi cho Docker lúc build | Thùng vật liệu giao cho xưởng |
| **Cache** | Kết quả cũ được dùng lại | Phần đã làm hôm qua, hôm nay khỏi làm lại |
| **Tag** | Nhãn phiên bản của image | Số đời xe |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Tự viết Dockerfile và đóng gói được ứng dụng Java |
| **Lần hai** | 5, 6, 8, 9, 10 | Build nhanh, image nhỏ, an toàn, chia sẻ được |
| **Khi ôn phỏng vấn** | 7, 11 | Phân biệt `CMD` và `ENTRYPOINT`, áp dụng cho Spring Boot |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Image đầu tiên của bạn

Bắt đầu với thứ nhỏ nhất: một trang web tĩnh. Tạo thư mục `my-site`, bên trong có **hai** file.

File `index.html`:

```html
<h1>Tiệm phở của An</h1>
```

File `Dockerfile` (viết đúng như vậy, **không có đuôi** `.txt`):

```dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
```

Đọc thành lời: *bắt đầu từ image `nginx`, rồi chép file `index.html` của tôi đè lên trang chủ mặc định.*

Mở dòng lệnh **trong thư mục đó**, rồi build và chạy:

```console
$ docker build -t my-site .
...
$ docker run -d --name site -p 8080:80 my-site
12b69b4ef3bf649a4b7f462cdb919790d6ce1957af3c837034f4e5ac3e357be1
$ curl -s localhost:8080
<h1>Tiệm phở của An</h1>
```

| Phần | Nghĩa |
| :--- | :--- |
| `docker build` | Làm theo Dockerfile |
| `-t my-site` | Đặt tên cho image là `my-site` |
| `.` | Dấu chấm: vật liệu nằm ở **thư mục hiện tại**. Rất hay bị quên |

Ở bài 2 bạn đã sửa trang chủ bằng `docker cp`, và xóa container là mất. Lần này trang chủ nằm **trong image**: tạo bao nhiêu container cũng có, gửi cho ai cũng có.

---

## 2. Image gồm nhiều lớp

### 2.1. Những tấm phim chồng lên nhau

Mỗi bước trong Dockerfile làm thay đổi file thì tạo ra một **lớp**. Lớp sau đặt chồng lên lớp trước, nhìn từ trên xuống sẽ thấy một ổ đĩa hoàn chỉnh.

![Các lớp của image xếp chồng: hệ điều hành, nginx, trang chủ của bạn, trên cùng là lớp ghi được của container](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/03-layers.png)

Xem các lớp bằng `docker history`, dòng trên cùng là lớp mới nhất:

```console
$ docker history --format "table {{.CreatedBy}}\t{{.Size}}" my-site
CREATED BY                                      SIZE
COPY index.html /usr/share/nginx/html/index.…   24.6kB
CMD ["nginx" "-g" "daemon off;"]                0B
STOPSIGNAL SIGQUIT                              0B
...
```

Dòng `COPY index.html` là của bạn, chỉ vài chục KB. Mọi dòng bên dưới là của image `nginx`.

### 2.2. Vì sao phải chia lớp?

- **Tiết kiệm ổ đĩa.** Mười image cùng dựa trên `nginx` thì phần `nginx` chỉ lưu **một lần**.
- **Tải nhanh.** Máy đã có lớp nào thì khỏi tải lại lớp đó.
- **Build nhanh.** Bước nào không đổi thì dùng lại kết quả cũ (mục 6).

### 2.3. Image chỉ đọc, container có thêm một lớp ghi

Image không bao giờ bị sửa. Khi tạo container, Docker đặt thêm **một lớp trống, ghi được** lên trên cùng. Mọi file bạn tạo hay sửa trong container nằm ở lớp đó:

```console
$ docker run --name note ubuntu:24.04 touch /ghi-chu.txt
$ docker diff note
A /ghi-chu.txt
$ docker rm note
note
```

`A` là *added*: file được thêm vào lớp ghi. `docker rm` vứt lớp này đi, nên dữ liệu mất. Đó là lý do đằng sau chuyện mất dữ liệu ở [bài 2](./02-containers.md#8-xóa-container-là-mất-dữ-liệu).

---

## 3. Đóng gói một ứng dụng Java

### 3.1. Chương trình

Một web nhỏ chỉ dùng Java có sẵn, không cần thư viện nào: trả về tên tiệm và thực đơn. Tạo thư mục `menu-app` với hai file.

File `App.java`:

```java
import com.sun.net.httpserver.HttpServer;
import java.net.InetSocketAddress;
import java.nio.file.Files;
import java.nio.file.Path;

public class App {
    public static void main(String[] args) throws Exception {
        String shop = System.getenv().getOrDefault("SHOP_NAME", "Tiệm phở");   // đọc biến môi trường

        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 0);
        server.createContext("/", exchange -> {
            byte[] body = (shop + "\n" + Files.readString(Path.of("menu.txt"))).getBytes("UTF-8");
            exchange.getResponseHeaders().set("Content-Type", "text/plain; charset=utf-8");
            exchange.sendResponseHeaders(200, body.length);
            exchange.getResponseBody().write(body);
            exchange.close();
        });
        server.start();
        System.out.println("Server started on port 8080");
    }
}
```

File `menu.txt`:

```text
Phở bò: 45000
Phở gà: 40000
```

Không hiểu hết code Java cũng không sao. Chỉ cần nhớ ba điều: nó nghe ở **cổng 8080**, đọc file `menu.txt`, và đọc biến môi trường `SHOP_NAME`.

### 3.2. Nghĩ trước khi viết

Muốn chạy chương trình này trên một máy trắng tinh, bạn phải làm gì? Cứ kể ra bằng lời, rồi dịch từng câu sang Dockerfile:

| Bằng lời | Trong Dockerfile |
| :--- | :--- |
| Cần một máy có Java 21 | `FROM eclipse-temurin:21-jdk` |
| Vào thư mục `/app` | `WORKDIR /app` |
| Chép code vào | `COPY . .` |
| Biên dịch | `RUN javac App.java` |
| Khi khởi động thì chạy chương trình | `CMD ["java", "App"]` |

File `Dockerfile`:

```dockerfile
FROM eclipse-temurin:21-jdk
WORKDIR /app
COPY . .
RUN javac App.java
EXPOSE 8080
CMD ["java", "App"]
```

### 3.3. Build và đọc màn hình

```console
$ docker build -t menu-app:1.0 .
[+] Building 3.7s (9/9) FINISHED                                                                       docker:default
 => [internal] load build definition from Dockerfile   0.0s
 => [internal] load metadata for docker.io/library/eclipse-temurin:21-jdk   0.0s
 => [internal] load .dockerignore   0.0s
 => [1/4] FROM docker.io/library/eclipse-temurin:21-jdk@sha256:5862dd513603a1ca39a4291842a71ad0396f471f518f27c5  2.4s
 => [internal] load build context   0.0s
 => [2/4] WORKDIR /app   0.2s
 => [3/4] COPY . .   0.0s
 => [4/4] RUN javac App.java   0.9s
 => exporting to image   0.1s
```

(Đã bỏ bớt các dòng phụ cho dễ nhìn.) Đọc từ trên xuống: Docker nạp Dockerfile, xem image nền, rồi làm lần lượt `[1/4]`, `[2/4]`, `[3/4]`, `[4/4]`, cuối cùng xuất ra image và đặt tên. Chữ `CACHED` nếu có nghĩa là dùng lại kết quả cũ.

### 3.4. Chạy

```console
$ docker run -d --name menu -p 8080:8080 -e SHOP_NAME="Phở An" menu-app:1.0
cfff6eef55706b75691aa8256ec66f9123e4fc5ba1839c8f65424259d745a7cb
```

```console
$ docker logs menu
Server started on port 8080
$ curl -s localhost:8080
Phở An
Phở bò: 45000
Phở gà: 40000
```

Bạn vừa đóng gói xong một ứng dụng. Gửi image này cho Bình, máy Bình **không cần cài Java** vẫn chạy được.

---

## 4. Các lệnh trong Dockerfile

### 4.1. Bảng tra

| Lệnh | Nghĩa | Ví dụ |
| :--- | :--- | :--- |
| `FROM` | Bắt đầu từ image nào. Luôn đứng đầu | `FROM eclipse-temurin:21-jdk` |
| `WORKDIR` | Vào thư mục, chưa có thì tạo. Các lệnh sau chạy ở đó | `WORKDIR /app` |
| `COPY` | Chép từ máy bạn vào image | `COPY menu.txt .` |
| `RUN` | Chạy một lệnh **lúc build** | `RUN javac App.java` |
| `ENV` | Đặt sẵn biến môi trường | `ENV SHOP_NAME="Phở An"` |
| `EXPOSE` | Ghi chú chương trình dùng cổng nào | `EXPOSE 8080` |
| `USER` | Từ đây chạy bằng tài khoản nào | `USER app` |
| `CMD` | Lệnh chạy **khi container khởi động** | `CMD ["java", "App"]` |

### 4.2. RUN và CMD: lúc nào chạy?

Đây là chỗ nhầm nhiều nhất.

![RUN chạy một lần lúc build và kết quả lưu vào image, CMD chạy mỗi lần container khởi động](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/03-run-vs-cmd.png)

| | `RUN` | `CMD` |
| :--- | :--- | :--- |
| Chạy khi nào | Lúc `docker build` | Lúc `docker run` |
| Chạy mấy lần | Một lần | Mỗi lần container khởi động |
| Kết quả | Lưu vào image | Là tiến trình chính của container |
| Viết được mấy dòng | Bao nhiêu cũng được | Chỉ dòng **cuối cùng** có tác dụng |
| Hợp với | Cài đặt, biên dịch | Khởi động chương trình |

> Viết `RUN java App` là sai: lúc build, chương trình web sẽ chạy mãi không dừng, và lệnh build đứng im không bao giờ xong.

### 4.3. EXPOSE không mở cổng

`EXPOSE 8080` chỉ là **lời ghi chú** cho người đọc. Muốn vào được từ bên ngoài vẫn phải có `-p` khi chạy.

---

## 5. Build context và .dockerignore

### 5.1. Dấu chấm gửi đi những gì?

Dấu `.` ở cuối lệnh build là **build context**: thùng vật liệu giao cho xưởng. Lệnh `COPY . .` sẽ chép **mọi thứ** trong thùng vào image, kể cả những thứ bạn không ngờ tới: thư mục `.git`, file log, file chứa mật khẩu.

Thử bỏ vào thư mục một file rác 50 MB (`old-backup.zip`) và một file mật khẩu (`.env`), rồi build thành bản `menu-app:big`:

```console
$ docker run --rm menu-app:big ls -A /app
.env
App.class
App.java
Dockerfile
menu.txt
old-backup.zip
$ docker run --rm menu-app:big cat .env
DB_PASSWORD=sieu-bi-mat
$ docker image ls menu-app
IMAGE          ID             DISK USAGE   CONTENT SIZE   EXTRA
menu-app:1.0   3eae1f9efdf0        619MB          198MB
menu-app:big   bd6347191837        719MB          248MB
```

Bản `big` phình ra: phần phải tải về (`CONTENT SIZE`) tăng đúng 50 MB. Chỗ chiếm trên ổ đĩa tăng gấp đôi số đó, vì Docker giữ cả bản nén lẫn bản đã bung. Nguy hiểm hơn, **mật khẩu đã nằm trong image**. Ai tải image về cũng đọc được.

### 5.2. Danh sách không cho lên xe

Tạo file `.dockerignore` cạnh Dockerfile, cách viết giống `.gitignore`:

```text
.git
.env
*.zip
*.class
target
Dockerfile
.dockerignore
```

Build lại rồi kiểm tra:

```console
$ docker run --rm menu-app:1.0 ls -A /app
App.class
App.java
menu.txt
```

Chỉ còn đúng những gì cần. **Project nào có Dockerfile thì cũng nên có `.dockerignore`.**

---

## 6. Cache: build lần sau nhanh hơn

### 6.1. Quy tắc

Lúc build, Docker xem từng bước: bước này có gì **thay đổi** so với lần trước không?

- Không đổi: dùng lại kết quả cũ, ghi `CACHED`.
- Có đổi: làm lại bước đó, và **mọi bước đứng sau nó**.

![Một bước thay đổi thì bước đó và tất cả các bước phía sau phải làm lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/03-cache.png)

### 6.2. Sửa thực đơn mà phải biên dịch lại?

Đổi giá trong `menu.txt` (không đụng tới code), rồi build lại với Dockerfile ở mục 3:

```console
$ docker build -t menu-app:1.1 .
[+] Building 1.0s (9/9) FINISHED                                                                       docker:default
 => [1/4] FROM docker.io/library/eclipse-temurin:21-jdk@sha256:5862dd513603a1ca39a4291842a71ad0396f471f518f27c5  0.0s
 => CACHED [2/4] WORKDIR /app   0.0s
 => [3/4] COPY . .   0.0s
 => [4/4] RUN javac App.java   0.8s
```

Bước `RUN javac` phải chạy lại, dù code Java không đổi một chữ. Vì sao? Vì `COPY . .` chép cả `menu.txt`. File này đổi nên bước `COPY` phải làm lại, và kéo theo mọi bước phía sau.

### 6.3. Thứ ít đổi đặt trước, thứ hay đổi đặt sau

```dockerfile
FROM eclipse-temurin:21-jdk
WORKDIR /app

COPY App.java .
RUN javac App.java

COPY menu.txt .

EXPOSE 8080
CMD ["java", "App"]
```

Build một lần cho có cache, đổi giá lần nữa, rồi build lại:

```console
$ docker build -t menu-app:1.3 .
[+] Building 0.2s (10/10) FINISHED                                                                     docker:default
 => [1/5] FROM docker.io/library/eclipse-temurin:21-jdk@sha256:5862dd513603a1ca39a4291842a71ad0396f471f518f27c5  0.0s
 => CACHED [2/5] WORKDIR /app   0.0s
 => CACHED [3/5] COPY App.java .   0.0s
 => CACHED [4/5] RUN javac App.java   0.0s
 => [5/5] COPY menu.txt .   0.0s
```

Lần này `RUN javac` ghi `CACHED`. Chỉ có bước chép thực đơn phải làm lại.

Với chương trình nhỏ, chênh lệch chỉ một hai giây. Với project thật, bước tốn thời gian nhất là **tải thư viện**, có khi vài phút. Xếp đúng thứ tự thì chỉ phải tải khi danh sách thư viện thay đổi (mục 11).

---

## 7. CMD và ENTRYPOINT

*Phần nâng cao, lần đầu học có thể bỏ qua.*

`CMD` là lệnh **mặc định**: người dùng gõ lệnh khác ở cuối `docker run` là nó bị thay hẳn. `ENTRYPOINT` là lệnh **cố định**: những gì gõ thêm sẽ được nối vào sau nó.

Thử với một image nhỏ, có cả hai. Tạo thư mục `hello` với `Dockerfile`:

```dockerfile
FROM ubuntu:24.04
ENTRYPOINT ["echo", "Xin chao"]
CMD ["ban"]
```

```console
$ docker build -t hello .
...
$ docker run --rm hello
Xin chao ban
$ docker run --rm hello An
Xin chao An
```

- Không gõ gì thêm: chạy `echo "Xin chao" ban`. `CMD` làm phần mặc định nối vào.
- Gõ thêm `An`: `CMD` bị thay, `ENTRYPOINT` giữ nguyên, thành `echo "Xin chao" An`.

| Muốn | Dùng |
| :--- | :--- |
| Ứng dụng web bình thường | Chỉ cần `CMD` |
| Image hoạt động như **một công cụ dòng lệnh** | `ENTRYPOINT` là tên công cụ, `CMD` là tham số mặc định |

> [!TIP]
> Luôn viết dạng có ngoặc vuông: `CMD ["java", "App"]`. Dạng này chạy thẳng chương trình của bạn làm tiến trình chính, nên nó nhận được yêu cầu dừng từ `docker stop`. Viết `CMD java App` thì có thể có một `sh` đứng giữa.

---

## 8. Multi-stage: image nhỏ hơn

### 8.1. Mang cả xưởng theo làm gì?

Để **biên dịch** cần JDK. Để **chạy** chỉ cần JRE, nhỏ hơn nhiều. Image ở mục 3 mang theo cả trình biên dịch và mã nguồn, giống như bán xe phở mà chở kèm cả máy hàn.

**Multi-stage build** dùng hai giai đoạn trong một Dockerfile: giai đoạn đầu để làm, giai đoạn sau chỉ lấy thành phẩm.

```dockerfile
# Giai đoạn 1: xưởng, có đủ đồ nghề
FROM eclipse-temurin:21-jdk AS build
WORKDIR /src
COPY App.java .
RUN javac -d out App.java

# Giai đoạn 2: chỉ mang những gì cần để chạy
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /src/out .
COPY menu.txt .
EXPOSE 8080
CMD ["java", "App"]
```

![Giai đoạn một dùng JDK để biên dịch, chỉ file class được chép sang giai đoạn hai dùng JRE](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/03-multi-stage.png)

- `AS build`: đặt tên cho giai đoạn đầu.
- `COPY --from=build`: chép từ giai đoạn đó sang, không phải từ máy bạn.
- Image cuối cùng **chỉ gồm giai đoạn cuối**. Xưởng bị bỏ lại.

### 8.2. So sánh

```console
$ docker image ls menu-app --format "table {{.Tag}}\t{{.Size}}"
TAG       SIZE
2.0       435MB
1.2       619MB
1.3       619MB
1.1       619MB
1.0       619MB
$ docker run --rm menu-app:1.3 ls /app
App.class
App.java
menu.txt
$ docker run --rm menu-app:2.0 ls /app
App.class
menu.txt
```

Bản `2.0` nhỏ hơn hẳn, và không còn mã nguồn `App.java`. Image nhỏ thì tải nhanh, và ít phần mềm thừa cũng có nghĩa là ít chỗ để kẻ xấu lợi dụng.

---

## 9. Hai lỗi bảo mật hay gặp

### 9.1. Chạy bằng tài khoản root

```console
$ docker run --rm menu-app:2.0 whoami
root
```

Mặc định, chương trình trong container chạy bằng `root`. Nếu ứng dụng bị chiếm quyền, kẻ tấn công có quyền cao nhất trong container. Hãy tạo một tài khoản thường rồi chuyển sang nó, thêm hai dòng **trước** `CMD`:

```dockerfile
# Giai đoạn 1: xưởng, có đủ đồ nghề
FROM eclipse-temurin:21-jdk AS build
WORKDIR /src
COPY App.java .
RUN javac -d out App.java

# Giai đoạn 2: chỉ mang những gì cần để chạy
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /src/out .
COPY menu.txt .
RUN useradd --system app
USER app
EXPOSE 8080
CMD ["java", "App"]
```

```console
$ docker run --rm menu-app:3.0 whoami
app
```

> Lệnh `useradd` có trong image dựa trên Ubuntu, Debian. Image `alpine` thì dùng `adduser -S app`.

### 9.2. Để mật khẩu trong image

Đừng bao giờ viết thế này:

```dockerfile
FROM ubuntu:24.04
ENV DB_PASSWORD=sieu-bi-mat
CMD ["bash"]
```

Ai có image cũng xem được, không cần chạy:

```console
$ docker history --format "{{.CreatedBy}}" leak
CMD ["bash"]
ENV DB_PASSWORD=sieu-bi-mat
CMD ["/bin/bash"]
...
```

Xóa ở bước sau cũng **không cứu được**: lớp cũ vẫn nằm trong image. Docker còn cảnh báo ngay lúc build bằng dòng `SecretsUsedInArgOrEnv`.

**Cách đúng:** image không chứa mật khẩu. Đưa vào lúc chạy, bằng `-e` hoặc `--env-file`:

```bash
docker run -d --env-file .env menu-app:3.0
```

File `.env` để trên máy, ghi tên nó vào cả `.gitignore` lẫn `.dockerignore`.

> [!CAUTION]
> Lỡ đẩy image có mật khẩu lên mạng thì phải **đổi mật khẩu ngay**. Xóa image là chưa đủ, vì có thể đã có người tải về.

---

## 10. Tag và đẩy lên Docker Hub

### 10.1. Bẫy của latest

`latest` **không có nghĩa là mới nhất**. Nó chỉ là tên mặc định khi bạn không ghi tag. Hôm nay `FROM mysql` là một phiên bản, vài tháng sau có thể là phiên bản khác, và ứng dụng tự nhiên hỏng.

| Viết | Khi build lại sau nửa năm |
| :--- | :--- |
| `FROM eclipse-temurin` | Có thể nhảy sang một đời Java khác |
| `FROM eclipse-temurin:21-jre` | Vẫn là Java 21, có thêm bản vá lỗi |

Quy tắc: **luôn ghi tag** trong `FROM`. Với image của mình, mỗi lần phát hành dùng một tag mới như `1.0`, `1.1`, đừng ghi đè lên tag cũ.

### 10.2. Đẩy lên

1. Tạo tài khoản miễn phí ở [Docker Hub](https://hub.docker.com). Giả sử tên tài khoản là `an2005`.
2. Đăng nhập, gắn tên đầy đủ, rồi đẩy:

```bash
docker login
docker tag menu-app:3.0 an2005/menu-app:3.0
docker push an2005/menu-app:3.0
```

Tên phải có dạng `TÀI-KHOẢN/TÊN:TAG` thì Docker mới biết đẩy vào kho của ai. Giờ ở **bất kỳ máy nào** có Docker:

```bash
docker run -d -p 8080:8080 an2005/menu-app:3.0
```

![Máy của An build và đẩy image lên Docker Hub, máy của Bình và máy chủ tải về chạy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/03-push.png)

> [!WARNING]
> Kho trên Docker Hub mặc định là **công khai**, cả thế giới tải được. Kiểm tra lại mục 9.2 trước khi đẩy.

---

## 11. Áp dụng cho Spring Boot

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Bạn sẽ gặp mẫu này trong gần như mọi project Spring Boot. Nó dùng lại đúng những gì vừa học: multi-stage, xếp thứ tự để tận dụng cache, tài khoản thường.

```dockerfile
# Giai đoạn 1: đóng gói bằng Maven
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
RUN mvn -B dependency:go-offline
COPY src ./src
RUN mvn -B package -DskipTests

# Giai đoạn 2: chỉ chạy
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /src/target/*.jar app.jar
RUN useradd --system app
USER app
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

> **Lưu ý:** đây là mẫu tham khảo, khác với các ví dụ khác trong bài, nó **chưa được chạy kiểm tra** kèm theo. Hãy thử với project của bạn và đổi phiên bản Java cho khớp với `pom.xml`.

**Vì sao chép `pom.xml` trước, `src` sau?** `pom.xml` ghi danh sách thư viện, ít khi đổi. Code trong `src` thì đổi cả chục lần mỗi ngày. Tách ra như vậy thì sửa code **không phải tải lại thư viện**.

**Bẫy `localhost`:** ứng dụng chạy trên máy bạn nối tới MySQL bằng `localhost:3306`. Khi vào container, `localhost` là **chính container đó**, không phải máy bạn, nên sẽ báo không kết nối được. Cấu hình nên đọc từ biến môi trường để đổi được lúc chạy:

```properties
spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/shop}
spring.datasource.password=${DB_PASSWORD}
```

Cách để container ứng dụng nói chuyện với container MySQL có ở [bài 5](./05-networks.md) và [bài 6](./06-docker-compose.md).

---

## 12. Đoán kết quả

### 12.1. Bước nào phải làm lại?

```dockerfile
FROM eclipse-temurin:21-jdk
WORKDIR /app
COPY App.java .
RUN javac App.java
COPY menu.txt .
CMD ["java", "App"]
```

Đã build một lần. Giờ bạn sửa **một chữ trong `App.java`** rồi build lại. Những bước nào phải làm lại?

<details>
<summary><b>Xem đáp án</b></summary>

`COPY App.java`, `RUN javac`, và cả `COPY menu.txt`, dù `menu.txt` không đổi. Một bước đổi thì mọi bước sau nó đều làm lại. `FROM` và `WORKDIR` dùng cache.

</details>

### 12.2. In ra gì?

```dockerfile
FROM ubuntu:24.04
CMD ["echo", "mot"]
CMD ["echo", "hai"]
```

<details>
<summary><b>Xem đáp án</b></summary>

```console
$ docker run --rm two
hai
$ docker run --rm two echo ba
ba
```

Chỉ `CMD` cuối cùng có tác dụng, nên ra `hai`. Gõ lệnh khác ở cuối `docker run` thì `CMD` bị thay hẳn, nên ra `ba`.

</details>

### 12.3. Sửa code rồi mà sao vẫn như cũ?

Bạn sửa `App.java`, gõ `docker stop menu` rồi `docker start menu`. Trang web có thay đổi không?

<details>
<summary><b>Xem đáp án</b></summary>

Không. Container được tạo từ image cũ, và image không tự cập nhật theo file trên máy bạn. Phải `docker build` lại, xóa container cũ, rồi `docker run` từ image mới.

</details>

---

## 13. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | `docker build` báo cần 1 tham số (*requires 1 argument*) | Quên dấu `.` ở cuối |
| 2 | `failed to read dockerfile: open Dockerfile: no such file` | Đứng sai thư mục, hoặc file bị lưu thành `Dockerfile.txt` |
| 3 | `COPY` báo `not found` | File không nằm trong build context, hoặc bị `.dockerignore` loại ra |
| 4 | Sửa code mà chạy vẫn ra bản cũ | Chưa build lại, hoặc chưa tạo container mới |
| 5 | Dùng `RUN` để khởi động ứng dụng | Build đứng mãi. Dùng `CMD` |
| 6 | Có `EXPOSE` mà vẫn không vào được | `EXPOSE` chỉ là ghi chú. Phải có `-p` |
| 7 | Sửa một dòng code mà build lại mất vài phút | `COPY . .` đặt trước bước tải thư viện. Chép file khai báo thư viện trước |
| 8 | Image nặng cả GB | Dùng multi-stage, image nền `jre`, thêm `.dockerignore` |
| 9 | Ghi mật khẩu bằng `ENV` hoặc `COPY .env` | Ai có image cũng đọc được. Đưa vào lúc chạy |
| 10 | `FROM` không ghi tag | Phiên bản tự nhảy lúc nào không hay |
| 11 | Ứng dụng trong container nối MySQL qua `localhost` | `localhost` là chính container đó |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - **Dockerfile** là bản hướng dẫn, `docker build` làm theo, kết quả là **image**.
> - Image gồm nhiều **lớp** chỉ đọc. Container thêm một lớp ghi được ở trên cùng.
> - `RUN` chạy **lúc build**. `CMD` chạy **lúc khởi động container**.
> - **Cache:** một bước đổi thì mọi bước sau làm lại. Thứ ít đổi đặt trước.
> - **Multi-stage:** làm ở giai đoạn đầu, chỉ mang thành phẩm sang giai đoạn cuối.
> - Luôn có `.dockerignore`, luôn ghi tag, không chạy bằng `root`, không để mật khẩu trong image.

| Muốn | Lệnh |
| :--- | :--- |
| Build image | `docker build -t menu-app:1.0 .` |
| Xem các lớp | `docker history menu-app:1.0` |
| Xem image có trên máy | `docker image ls` |
| Đặt thêm tên | `docker tag menu-app:1.0 an2005/menu-app:1.0` |
| Đẩy lên / tải về | `docker push ...` / `docker pull ...` |
| Build lại từ đầu, bỏ cache | `docker build --no-cache -t menu-app:1.0 .` |

**Trả lời phỏng vấn trong 30 giây:** *"Em viết Dockerfile dạng multi-stage: giai đoạn đầu dùng JDK và Maven để build, giai đoạn sau chỉ dùng JRE và chép file jar sang, nên image nhỏ và không chứa mã nguồn. Em chép `pom.xml` và tải thư viện trước rồi mới chép `src`, để sửa code không phải tải lại thư viện nhờ cache theo lớp. Em ghi rõ tag cho image nền, chạy bằng tài khoản thường, và đưa mật khẩu vào lúc chạy chứ không để trong image."*

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** mỗi bài làm trong một thư mục riêng. Bí quá 10 phút thì mở gợi ý.

### 15.1. Dễ: Image lời chào

Viết một Dockerfile từ `ubuntu:24.04` sao cho `docker run --rm chao` in ra `Chao mung den voi Docker`.

<details>
<summary><b>Gợi ý</b></summary>

Chỉ cần hai dòng. Lệnh in chữ là `echo`. Chữ phải in **lúc chạy**, vậy dùng `RUN` hay `CMD`?

</details>

<details>
<summary><b>Lời giải</b></summary>

```dockerfile
FROM ubuntu:24.04
CMD ["echo", "Chao mung den voi Docker"]
```

```console
$ docker build -t chao .
...
$ docker run --rm chao
Chao mung den voi Docker
```

Dùng `RUN echo ...` thì chữ chỉ hiện lúc build, chạy container sẽ không thấy gì.

</details>

### 15.2. Vừa: Sửa một Dockerfile tệ

Dockerfile này chạy được, nhưng có ít nhất **bốn** điểm chưa tốt. Hãy tìm và viết lại.

```dockerfile
FROM eclipse-temurin
COPY . .
ENV DB_PASSWORD=123456
RUN javac App.java
CMD java App
```

<details>
<summary><b>Gợi ý</b></summary>

Soi từng dòng: tag đâu? Chép vào thư mục nào? Có gì không nên để ai thấy? Lúc chạy có cần trình biên dịch không? Chạy bằng tài khoản nào?

</details>

<details>
<summary><b>Lời giải</b></summary>

| Vấn đề | Sửa |
| :--- | :--- |
| `FROM` không có tag | Ghi rõ `21-jdk`, `21-jre` |
| Không có `WORKDIR`, file nằm lẫn với hệ thống ở thư mục gốc | `WORKDIR /app` |
| `COPY . .` chép mọi thứ | Chép đúng file cần, thêm `.dockerignore` |
| Mật khẩu nằm trong image | Bỏ `ENV`, đưa vào lúc chạy bằng `-e` |
| Image cuối có cả JDK và mã nguồn | Multi-stage |
| `CMD` không có ngoặc vuông | `CMD ["java", "App"]` |
| Chạy bằng `root` | Thêm `useradd` và `USER` |

Bản viết lại chính là Dockerfile ở [mục 9.1](#91-chạy-bằng-tài-khoản-root).

</details>

### 15.3. Khó: Một image, hai tiệm

Từ **một** image `menu-app:3.0`, chạy hai tiệm cùng lúc: "Phở An" ở cổng 8081 và "Phở Bình" ở cổng 8082. Riêng tiệm của Bình phải có thực đơn khác, mà **không được build image mới**.

<details>
<summary><b>Gợi ý</b></summary>

Tên tiệm là biến môi trường. Thực đơn là file `/app/menu.txt` trong container, và chương trình đọc lại file này ở mỗi lượt truy cập. Bài 2 có một lệnh chép file vào container đang chạy.

</details>

<details>
<summary><b>Lời giải</b></summary>

Tạo file `menu-binh.txt` có một dòng `Phở chay: 35000`, rồi:

```console
$ docker run -d --name an -p 8081:8080 -e SHOP_NAME="Phở An" menu-app:3.0
af23253e0f4c41b9eaa1fd5396a19fcfd82b76db2352f746eb45328df8c98ff6
$ docker run -d --name binh -p 8082:8080 -e SHOP_NAME="Phở Bình" menu-app:3.0
3c109288c1371f17132cbb272cd4c8336e260885b6647e0ee4db9def0f8bcb7a
$ docker cp menu-binh.txt binh:/app/menu.txt
```

```console
$ curl -s localhost:8081
Phở An
Phở bò: 55000
Phở gà: 50000
$ curl -s localhost:8082
Phở Bình
Phở chay: 35000
```

Đây là ý tưởng quan trọng: **một image dùng cho mọi nơi, khác nhau ở cấu hình đưa vào lúc chạy**. Máy bạn, máy chạy thử, máy chủ thật đều dùng chung một image đã được kiểm tra.

`docker cp` thì vẫn mất khi xóa container. Cách bền hơn là gắn file từ máy bạn vào container bằng `-v`, xem ở [bài 4](./04-volumes.md#3-bind-mount-sửa-trên-máy-container-thấy-ngay).

</details>

---

## 16. Câu hỏi ôn tập

### Image và lớp

<details>
<summary><b>Câu 1:</b> Dockerfile là gì?</summary>

Là file chữ ghi từng bước để đóng gói một image. `docker build` làm theo file này.

</details>

<details>
<summary><b>Câu 2:</b> Lớp (layer) của image là gì?</summary>

Là phần thay đổi về file do một bước trong Dockerfile tạo ra. Các lớp xếp chồng lên nhau thành image.

</details>

<details>
<summary><b>Câu 3:</b> Kể hai lợi ích của việc chia image thành lớp.</summary>

Nhiều image dùng chung lớp nên đỡ tốn ổ đĩa và tải nhanh, và build lại nhanh vì dùng lại được lớp cũ.

</details>

<details>
<summary><b>Câu 4:</b> Container khác image ở lớp nào?</summary>

Container có thêm một lớp ghi được ở trên cùng. Các lớp của image thì chỉ đọc.

</details>

<details>
<summary><b>Câu 5:</b> Lệnh nào xem các lớp của một image?</summary>

`docker history TÊN_IMAGE`. Mỗi dòng là một bước, kèm dung lượng. Dùng nó để tìm xem bước nào làm image phình to.

</details>

### Viết Dockerfile

<details>
<summary><b>Câu 6:</b> <code>FROM</code> dùng để làm gì?</summary>

Chọn image nền để xây tiếp lên. Nó đứng đầu Dockerfile. Ví dụ `FROM eclipse-temurin:21-jre`. Chỉ có `ARG` và dòng chú thích mới được đứng trước nó.

</details>

<details>
<summary><b>Câu 7:</b> <code>WORKDIR /app</code> làm gì?</summary>

Chuyển vào thư mục `/app`, chưa có thì tạo. Các lệnh sau đều chạy ở đó.

</details>

<details>
<summary><b>Câu 8:</b> <code>RUN</code> và <code>CMD</code> khác nhau thế nào?</summary>

`RUN` chạy một lần lúc build và lưu kết quả vào image. `CMD` chạy mỗi lần container khởi động.

</details>

<details>
<summary><b>Câu 9:</b> Dockerfile có hai dòng <code>CMD</code> thì sao?</summary>

Chỉ dòng cuối cùng có tác dụng. Các dòng trước bị bỏ qua, không có cảnh báo khi chạy. Muốn chạy hai việc lúc khởi động thì viết một file `start.sh`, hoặc tốt hơn là tách thành hai container.

</details>

<details>
<summary><b>Câu 10:</b> <code>EXPOSE 8080</code> có mở cổng ra ngoài không?</summary>

Không, chỉ là ghi chú. Muốn truy cập được phải dùng `-p` khi chạy.

</details>

<details>
<summary><b>Câu 11:</b> Dấu <code>.</code> cuối lệnh <code>docker build -t app .</code> nghĩa là gì?</summary>

Là build context: thư mục hiện tại, nơi Docker lấy file để `COPY`.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao không viết <code>RUN java App</code> để chạy ứng dụng web?</summary>

Nó chạy ngay lúc build và không bao giờ kết thúc, nên lệnh build đứng mãi.

</details>

<details>
<summary><b>Câu 13:</b> Sửa code xong, <code>docker start</code> lại container cũ thì có thấy thay đổi không?</summary>

Không. Phải build lại image rồi tạo container mới từ image đó.

</details>

### Build nhanh và gọn

<details>
<summary><b>Câu 14:</b> <code>.dockerignore</code> dùng để làm gì?</summary>

Loại những file không cần hoặc không được phép vào image, như `.git`, `.env`, file rác.

</details>

<details>
<summary><b>Câu 15:</b> Quy tắc cache khi build là gì?</summary>

Bước không đổi thì dùng lại kết quả cũ. Bước nào đổi thì nó và mọi bước phía sau phải làm lại.

</details>

<details>
<summary><b>Câu 16:</b> Nên sắp xếp Dockerfile theo thứ tự nào để tận dụng cache?</summary>

Thứ ít thay đổi đặt trước, thứ hay thay đổi đặt sau. Với Java: image nền, rồi `pom.xml` và thư viện, cuối cùng mới tới `src`. Sửa một dòng code thì chỉ phải làm lại phần cuối.

</details>

<details>
<summary><b>Câu 17:</b> Với Maven, vì sao chép <code>pom.xml</code> trước rồi mới chép <code>src</code>?</summary>

`pom.xml` ít đổi, nên bước tải thư viện được giữ trong cache dù code thay đổi liên tục.

</details>

<details>
<summary><b>Câu 18:</b> Multi-stage build là gì?</summary>

Là Dockerfile có nhiều giai đoạn. Giai đoạn đầu để build, giai đoạn cuối chỉ chép thành phẩm sang nên image nhỏ.

</details>

<details>
<summary><b>Câu 19:</b> <code>COPY --from=build</code> nghĩa là gì?</summary>

Chép file từ giai đoạn tên `build`, không phải từ máy của bạn.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao image để chạy nên dùng <code>jre</code> thay vì <code>jdk</code>?</summary>

Lúc chạy không cần trình biên dịch. JRE nhỏ hơn và ít phần thừa hơn.

</details>

<details>
<summary><b>Câu 21:</b> Lệnh nào build lại từ đầu, không dùng cache?</summary>

`docker build --no-cache -t TÊN .` Dùng khi nghi cache đang giữ một thứ cũ, ví dụ gói cài bằng `apt-get` đã có bản mới. Build sẽ chậm hơn nhiều.

</details>

### CMD, ENTRYPOINT và tag

<details>
<summary><b>Câu 22:</b> <code>CMD</code> và <code>ENTRYPOINT</code> khác nhau thế nào khi gõ thêm lệnh sau tên image?</summary>

`CMD` bị thay hẳn. `ENTRYPOINT` giữ nguyên, phần gõ thêm được nối vào sau nó.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao nên viết <code>CMD ["java", "App"]</code> có ngoặc vuông?</summary>

Chương trình chạy thẳng làm tiến trình chính, nên nhận được yêu cầu dừng từ `docker stop`.

</details>

<details>
<summary><b>Câu 24:</b> Tag <code>latest</code> có phải luôn là bản mới nhất không?</summary>

Không. Nó chỉ là tag mặc định khi không ghi gì. Người phát hành quên gắn lại thì `latest` vẫn trỏ vào bản cũ. Đã tải về máy rồi thì nó cũng không tự cập nhật, phải `docker pull`.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao nên ghi rõ tag trong <code>FROM</code>?</summary>

Để build lại sau này vẫn ra cùng đời phiên bản, không bị nhảy bất ngờ.

</details>

<details>
<summary><b>Câu 26:</b> Muốn đẩy image lên Docker Hub, tên phải có dạng gì?</summary>

`TÀI-KHOẢN/TÊN:TAG`, ví dụ `an2005/menu-app:3.0`. Image đang có tên khác thì gắn thêm tên bằng `docker tag menu-app:3.0 an2005/menu-app:3.0`, rồi `docker login` và `docker push`.

</details>

### An toàn và vận hành

<details>
<summary><b>Câu 27:</b> Vì sao không nên chạy ứng dụng bằng <code>root</code> trong container?</summary>

Nếu ứng dụng bị chiếm quyền, kẻ tấn công sẽ có quyền cao nhất trong container.

</details>

<details>
<summary><b>Câu 28:</b> Đặt mật khẩu bằng <code>ENV</code> trong Dockerfile thì nguy hiểm ở đâu?</summary>

Ai có image cũng đọc được bằng `docker history` hoặc `docker inspect`.

</details>

<details>
<summary><b>Câu 29:</b> Mật khẩu nên đưa vào container bằng cách nào?</summary>

Đưa vào lúc chạy, bằng `-e` hoặc `--env-file`, không lưu trong image.

</details>

<details>
<summary><b>Câu 30:</b> Ứng dụng trong container gọi <code>localhost:3306</code> để tới MySQL trên máy bạn, vì sao không được?</summary>

`localhost` bên trong container là chính container đó, không phải máy bạn.

</details>

---

| [« Bài 2: Làm việc với container](./02-containers.md) | [Về đầu trang](#bài-3-image-và-dockerfile-images-and-dockerfile) | [Bài 4: Lưu giữ dữ liệu »](./04-volumes.md) |
| :--- | :---: | ---: |
