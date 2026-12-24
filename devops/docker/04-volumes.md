# Bài 4: Lưu giữ dữ liệu (Volumes and Bind Mounts)

> **Docker · Bài 4**
>
> Container là thứ dùng xong thì bỏ, nhưng dữ liệu thì không được bỏ. Bài này dạy bạn để dữ liệu ở **đúng chỗ**: volume cho database, bind mount cho code đang viết. Bạn cũng sẽ tự tay sao lưu một database, xóa sạch nó, rồi cứu lại.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể được ba chỗ có thể chứa dữ liệu, và chỗ nào mất khi xóa container
- [x] Tạo, xem, dùng chung và xóa volume
- [x] Dùng bind mount để sửa file trên máy mà container thấy ngay
- [x] Tránh các bẫy hay gặp: file bị che, sai quyền, gõ nhầm đường dẫn
- [x] Sao lưu và khôi phục dữ liệu MySQL chạy bằng Docker

**Bản đồ bài học:**

```mermaid
mindmap
  root((Dữ liệu))
    Ba chỗ chứa
      Lớp ghi
      Volume
      Bind mount
    Volume
      Tạo và gắn
      Dùng chung
      Không tên
    Bind mount
      Sửa code thấy ngay
      Chỉ đọc
      Quyền file
    An toàn
      Sao lưu
      Khôi phục
      Dọn dẹp
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Trước mỗi lần xóa container, hãy **đoán to**: "dữ liệu còn hay mất?" rồi mới gõ lệnh.
> 2. Khi dạy mục 3, mở file HTML và trình duyệt cạnh nhau. Sửa file, tải lại trang, cả lớp thấy ngay bind mount là gì.
> 3. Nhất định phải làm phần sao lưu ở mục 6. Đây là kỹ năng cứu bạn vào một ngày xui xẻo.

> [!NOTE]
> **Kiến thức cần có trước:** chạy được MySQL bằng Docker và hiểu vì sao xóa container thì mất dữ liệu ([bài 2, mục 8](./02-containers.md#8-xóa-container-là-mất-dữ-liệu)).
>
> **Cách đọc khung lệnh:** dòng bắt đầu bằng `$` là lệnh bạn gõ (**không gõ dấu `$`**), các dòng còn lại là kết quả máy in ra. Dấu `...` là phần đã lược bớt.
>
> **Môi trường:** Docker Engine 29 trên Linux. PowerShell trên Windows dùng được mọi lệnh trong bài, trừ dấu `\` xuống dòng: hãy viết lệnh trên một dòng.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Ba chỗ chứa dữ liệu](#1-ba-chỗ-chứa-dữ-liệu)
2. [Volume](#2-volume)
3. [Bind mount: sửa trên máy, container thấy ngay](#3-bind-mount-sửa-trên-máy-container-thấy-ngay)
4. [Bốn cái bẫy](#4-bốn-cái-bẫy)
5. [Quyền file trên Linux](#5-quyền-file-trên-linux)
6. [Sao lưu và khôi phục](#6-sao-lưu-và-khôi-phục)
7. [Chọn loại nào, và dọn dẹp](#7-chọn-loại-nào-và-dọn-dẹp)
8. [Ví dụ tổng hợp: database có sẵn dữ liệu mẫu](#8-ví-dụ-tổng-hợp-database-có-sẵn-dữ-liệu-mẫu)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Xe phở của An chạy tốt suốt một năm. Rồi An đổi xe mới to hơn, xe cũ đem bỏ bãi phế liệu. Tối về An mới giật mình: **cuốn sổ ghi khách nợ nằm trong ngăn kéo xe cũ**.

Rút kinh nghiệm, An làm hai việc:

- Sổ nợ cất trong **két sắt ở nhà**. Đổi bao nhiêu xe thì sổ vẫn còn.
- Bảng thực đơn thì treo ở **cửa sổ nhà mình**, xe đỗ ngay bên cạnh. Ở nhà sửa giá, khách đứng ở xe thấy liền.

![Để sổ trong xe thì đổi xe là mất, cất trong két sắt thì còn, treo thực đơn ở cửa sổ thì sửa là thấy ngay](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/04-story.png)

Ngăn kéo trên xe là **lớp ghi của container**. Két sắt là **volume**. Cửa sổ là **bind mount**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Lớp ghi** | Chỗ chứa tạm nằm trong container | Ngăn kéo trên xe |
| **Volume** | Chỗ chứa do Docker quản lý, nằm ngoài container | Két sắt ở nhà |
| **Bind mount** | Gắn thẳng một thư mục trên máy bạn vào container | Cửa sổ nhìn thẳng vào nhà |
| **Gắn (mount)** | Cho container thấy một chỗ chứa tại một đường dẫn | Kê két sắt vào một góc xe |
| **Chỉ đọc (read-only)** | Xem được, không sửa được | Bảng treo sau tấm kính |
| **Sao lưu (backup)** | Bản chép dự phòng để ở chỗ khác | Bản photo cuốn sổ |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Biết để dữ liệu ở đâu, dùng được cả hai cách |
| **Lần hai** | 4, 6, 8 | Tránh các bẫy, sao lưu và khôi phục được |
| **Khi ôn phỏng vấn** | 5, 7 | Xử lý chuyện quyền file, chọn đúng loại, dọn dẹp |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Ba chỗ chứa dữ liệu

![Ba chỗ chứa: lớp ghi trong container, volume do Docker quản lý, thư mục trên máy bạn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/04-three-places.png)

| | Lớp ghi | Volume | Bind mount |
| :--- | :--- | :--- | :--- |
| Nằm ở đâu | Trong container | Khu vực riêng của Docker | Thư mục bạn chọn trên máy |
| Xóa container thì | **Mất** | Còn | Còn |
| Ai quản lý | Docker | Docker | Bạn |
| Dùng cho | File tạm | Dữ liệu của database | Code, file cấu hình |
| Cách viết | (không làm gì) | `-v ten:/duong-dan` | `-v /thu-muc-may:/duong-dan` |

Nhìn vào phần **bên trái dấu hai chấm** là phân biệt được ngay:

- Là một **cái tên** (`db-data`): volume.
- Là một **đường dẫn** (có dấu `/`, `./` hoặc `C:\`): bind mount.

---

## 2. Volume

### 2.1. Tạo và gắn

```console
$ docker volume create notes
notes
$ docker run --rm -v notes:/data ubuntu:24.04 bash -c "echo 'An no 50000' > /data/so-no.txt"
$ docker run --rm -v notes:/data ubuntu:24.04 cat /data/so-no.txt
An no 50000
```

Hai lệnh `docker run` là **hai container khác nhau**. Cái đầu ghi xong thì tự xóa (`--rm`), cái sau vẫn đọc được, vì sổ nằm trong volume `notes`.

`docker volume create` không bắt buộc: gắn một volume chưa có thì Docker tự tạo.

### 2.2. Xem volume

```console
$ docker volume ls
DRIVER    VOLUME NAME
local     notes
$ docker volume inspect notes
[
    {
        "CreatedAt": "2026-12-23T17:34:50+07:00",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/notes/_data",
        "Name": "notes",
        "Options": null,
        "Scope": "local"
    }
]
```

`Mountpoint` là chỗ thật trên ổ đĩa. Trên Windows và Mac, chỗ đó nằm trong Linux nhỏ của Docker Desktop, nên bạn không tìm thấy bằng File Explorer. Muốn xem bên trong thì dùng một container, như lệnh `cat` ở trên.

### 2.3. Nhiều container dùng chung

Một container ghi, container khác đọc, cùng lúc:

```console
$ docker run -d --name writer -v notes:/data ubuntu:24.04 bash -c "while true; do date +%T >> /data/log.txt; sleep 1; done"
d33852d8107df5fa42a0341e92bdf6674134865dc7cc578bd1647b7e95197f0e
```

```console
$ docker run --rm -v notes:/data ubuntu:24.04 tail -2 /data/log.txt
10:34:53
10:34:54
$ docker rm -f writer
writer
```

> [!CAUTION]
> Dùng chung **file** thì được, nhưng đừng cho **hai container MySQL** gắn chung một volume. Mỗi MySQL tưởng mình là chủ duy nhất, cùng ghi vào thì hỏng dữ liệu.

### 2.4. Xóa volume

```console
$ docker volume rm notes
notes
```

Lệnh này **không hỏi lại** và không có thùng rác. Volume đang có container gắn vào (kể cả container đã dừng) thì Docker không cho xóa, coi như một lớp bảo vệ.

---

## 3. Bind mount: sửa trên máy, container thấy ngay

### 3.1. Thử với trang web

Tạo thư mục `site` có file `index.html`:

```html
<h1>Phở bò 45000</h1>
```

Đứng ở thư mục **chứa** `site`, chạy:

```console
$ docker run -d --name web -p 8080:80 -v "$(pwd)/site:/usr/share/nginx/html" nginx
3203d39cc514580bf9e0a3fa06c09c21859181f93e4c7a8479c8d239a4fabb7b
```

```console
$ curl -s localhost:8080
<h1>Phở bò 45000</h1>
```

`$(pwd)` là thư mục hiện tại, máy tự điền vào. Giờ mở `index.html` bằng trình soạn thảo, đổi giá thành 50000 rồi lưu. **Không chạm vào Docker**, chỉ tải lại trang:

```console
$ curl -s localhost:8080
<h1>Phở bò 50000</h1>
```

![Sửa file trên máy bạn, container nhìn thấy ngay vì cả hai cùng nhìn vào một thư mục](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/04-bind-mount.png)

Không có bước chép nào cả. Container và bạn đang nhìn vào **cùng một file**. Vì vậy bind mount rất hợp lúc đang viết code.

### 3.2. Chiều ngược lại, và cách khóa

Cùng một file nghĩa là container **cũng sửa và xóa được** file trên máy bạn. Chỉ cần đọc thì thêm `:ro` (*read-only*) ở cuối:

```console
$ docker rm -f web
web
$ docker run -d --name web -p 8080:80 -v "$(pwd)/site:/usr/share/nginx/html:ro" nginx
40947fc85b62a62444990baf1739efa34c6cb2907fe0df991e43899595f473b3
$ docker exec web rm /usr/share/nginx/html/index.html
rm: cannot remove '/usr/share/nginx/html/index.html': Read-only file system
```

*Read-only file system*: container không xóa được nữa. File cấu hình thì nên luôn thêm `:ro`.

### 3.3. Dùng nhờ công cụ mà không cài

Bind mount còn cho phép chạy công cụ trong container trên file của bạn. Ví dụ máy không cài JDK, nhưng muốn biên dịch `Hello.java`:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello from a container");
    }
}
```

```console
$ docker run --rm -v "$(pwd):/work" -w /work eclipse-temurin:21-jdk javac Hello.java
$ docker run --rm -v "$(pwd):/work" -w /work eclipse-temurin:21-jdk java Hello
Hello from a container
```

`-w /work` nghĩa là đứng ở thư mục `/work` trong container. File `Hello.class` được tạo ra nằm ngay trên máy bạn.

---

## 4. Bốn cái bẫy

### 4.1. Bind mount che mất nội dung có sẵn

Image `nginx` có sẵn trang chào ở `/usr/share/nginx/html`. Gắn một thư mục **trống** của bạn đè lên:

```console
$ docker run --rm nginx ls /usr/share/nginx/html
index.html
$ docker run --rm -v "$(pwd)/empty:/usr/share/nginx/html" nginx ls /usr/share/nginx/html
```

Lệnh thứ hai không in ra gì. File cũ không bị xóa, chỉ bị **che** như trải tấm bạt lên trên. Bỏ `-v` ra là thấy lại.

### 4.2. Volume mới thì lại được chép nội dung vào

Làm y hệt, nhưng với một **volume mới tinh**:

```console
$ docker run --rm -v web-data:/usr/share/nginx/html nginx ls /usr/share/nginx/html
index.html
$ docker volume rm web-data
web-data
```

Có file! Docker thấy volume trống nên chép nội dung có sẵn của image vào. Chuyện này **chỉ xảy ra với volume trống**, không xảy ra với bind mount.

![Bind mount che nội dung có sẵn, còn volume trống thì được chép nội dung vào](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/04-cover-vs-copy.png)

### 4.3. Gõ sai đường dẫn mà không báo lỗi

Gõ nhầm tên thư mục thành `stie`:

```console
$ docker run --rm -v "$(pwd)/stie:/usr/share/nginx/html" nginx ls /usr/share/nginx/html
$ ls -d stie
stie
```

Docker không báo lỗi. Nó **tự tạo** một thư mục trống tên `stie` rồi gắn vào, và bạn ngồi thắc mắc vì sao trang web trống. Muốn được báo lỗi thì dùng cách viết dài `--mount`:

```console
$ docker run --rm --mount type=bind,source="$(pwd)/khong-co",target=/usr/share/nginx/html nginx ls
docker: Error response from daemon: invalid mount config for type "bind": bind source path does not exist: /home/an/khong-co

Run 'docker run --help' for more information
```

`--mount` dài hơn nhưng rõ ràng và nghiêm khắc hơn. `-v` ngắn, hợp gõ tay.

### 4.4. Quên ./ nên thành volume

```bash
docker run -v site:/usr/share/nginx/html nginx      # volume tên "site"
docker run -v ./site:/usr/share/nginx/html nginx    # thư mục site trên máy
```

Thiếu `./` là Docker hiểu thành **tên volume**. Bạn sửa file trong thư mục `site` cả buổi mà trang web không đổi.

---

## 5. Quyền file trên Linux

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Mục này dành cho người dùng Linux. Docker Desktop trên Windows và Mac tự lo phần lớn chuyện này.

Container mặc định chạy bằng `root`, nên file nó tạo ra trên máy bạn cũng thuộc về `root`:

```console
$ docker run --rm -v "$(pwd)/out:/out" ubuntu:24.04 touch /out/a.txt
$ docker run --rm -v "$(pwd)/out:/out" --user 1000:1000 ubuntu:24.04 touch /out/b.txt
$ ls -ln out | tail -2
-rw-r--r-- 1    0    0 0 Dec 23 17:35 a.txt
-rw-r--r-- 1 1000 1000 0 Dec 23 17:35 b.txt
```

Cột thứ ba là số của chủ file. `a.txt` thuộc về số `0`, tức là `root`, nên bạn muốn xóa phải dùng `sudo`. `b.txt` thuộc về số `1000`, thường là tài khoản đầu tiên trên máy Ubuntu.

Vậy khi container cần ghi file ra máy bạn, hãy thêm `--user "$(id -u):$(id -g)"`: chạy bằng đúng số của bạn.

---

## 6. Sao lưu và khôi phục

### 6.1. Volume không phải là sao lưu

Volume giữ dữ liệu khi **container** bị xóa. Nhưng nếu ổ đĩa hỏng, hoặc ai đó gõ `docker volume rm`, thì mất hết. Sao lưu là phải có **một bản chép ở chỗ khác**.

### 6.2. Cách 1: xuất ra file SQL

Chuẩn bị một database có dữ liệu:

```bash
docker run -d --name db -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=shop \
  -v db-data:/var/lib/mysql mysql:8.4
# chờ MySQL sẵn sàng, rồi:
docker exec db mysql -uroot -psecret shop \
  -e "CREATE TABLE debts (name VARCHAR(20), amount INT); INSERT INTO debts VALUES ('An', 50000), ('Binh', 30000);"
```

`mysqldump` là công cụ có sẵn trong image MySQL, nó viết lại cả database thành các câu SQL:

```console
$ docker exec db mysqldump -uroot -psecret -r /tmp/shop.sql shop
$ docker cp db:/tmp/shop.sql ./shop.sql
$ grep INSERT shop.sql
INSERT INTO `debts` VALUES ('An',50000),('Binh',30000);
```

File `shop.sql` giờ nằm trên máy bạn, chép đi đâu cũng được. Đọc vào thấy ngay dữ liệu.

**Thảm họa xảy ra:** ai đó xóa cả container lẫn volume.

```console
$ docker rm -f db
db
$ docker volume rm db-data
db-data
```

**Cứu lại:** tạo MySQL mới, rồi cho nó chạy file SQL.

```console
$ docker run -d --name db -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=shop -v db-data:/var/lib/mysql mysql:8.4
2a3d43d2fed910970f3aac15759313d066d160bfe3d6d9b968c136adcdd13d57
$ docker cp shop.sql db:/tmp/shop.sql
$ docker exec db mysql -uroot -psecret shop -e "source /tmp/shop.sql"
$ docker exec db mysql -uroot -psecret shop -e "SELECT * FROM debts;"
name	amount
An	50000
Binh	30000
```

![Xuất database ra file SQL trên máy, xóa sạch, tạo MySQL mới rồi nạp file SQL vào là có lại dữ liệu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/04-backup.png)

### 6.3. Cách 2: nén cả volume

Cách này dùng cho **mọi loại** volume, không chỉ database. Ý tưởng: chạy một container nhỏ, gắn cả volume lẫn thư mục trên máy, rồi nén từ bên này sang bên kia.

```console
$ docker stop db
db
$ docker run --rm -v db-data:/data:ro -v "$(pwd):/backup" ubuntu:24.04 tar czf /backup/db-data.tgz -C /data .
$ ls -sh db-data.tgz
3.4M db-data.tgz
```

Khôi phục thì làm ngược lại, giải nén vào một volume mới:

```console
$ docker run --rm -v db-new:/data -v "$(pwd):/backup" ubuntu:24.04 tar xzf /backup/db-data.tgz -C /data
```

| | File SQL (`mysqldump`) | Nén volume (`tar`) |
| :--- | :--- | :--- |
| Phải dừng database | Không | **Có**, nếu không file có thể dở dang |
| Chuyển sang phiên bản MySQL khác | Thường được | Rủi ro, nên cùng phiên bản |
| Dùng cho dữ liệu khác | Không | Được |
| Nên dùng khi | Sao lưu database hằng ngày | Chép nguyên volume sang máy khác |

> [!IMPORTANT]
> Bản sao lưu **chưa từng khôi phục thử** thì chưa phải là bản sao lưu. Lâu lâu hãy thử nạp nó vào một container mới như trên.

---

## 7. Chọn loại nào, và dọn dẹp

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```mermaid
flowchart TD
    A{"Xóa container rồi,<br/>còn cần dữ liệu không?"} -- "Không" --> B["Để trong container,<br/>không cần gắn gì"]
    A -- "Có" --> C{"Bạn có cần tự tay<br/>mở, sửa file đó không?"}
    C -- "Có: code, cấu hình" --> D["Bind mount<br/>chỉ đọc thì thêm :ro"]
    C -- "Không: dữ liệu của database" --> E["Volume có tên"]
```

**Vì sao database nên dùng volume mà không dùng bind mount?** Trên Windows và Mac, bind mount phải đi qua cầu nối giữa hai hệ điều hành nên chậm hơn, và hay gặp chuyện quyền file. Volume nằm hẳn trong Linux nên nhanh và êm.

**Volume không tên:** nhiều image như `mysql` tự tạo volume khi bạn không đặt tên. Tên của nó là một chuỗi dài ngẫu nhiên, và chúng dồn lại theo thời gian. Xóa container bằng `docker rm -v` thì volume không tên đi theo luôn.

```console
$ docker run -d --name tmp-db -e MYSQL_ROOT_PASSWORD=secret mysql:8.4
d9d6f1b532b39c5b3581d3626ac5bb2bcc4424a433c5432c99ffefc6c3482465
$ docker volume ls
DRIVER    VOLUME NAME
local     795b5cf4cfc2678859ae29bcc867a71d72ba13f6c9e783c052d88553965c824c
$ docker rm -f -v tmp-db
tmp-db
$ docker volume ls
DRIVER    VOLUME NAME
```

Lỡ còn sót thì `docker volume prune` xóa các volume **không tên** mà không container nào dùng. Thêm `-a` là xóa **cả volume có tên**, rất nguy hiểm.

---

## 8. Ví dụ tổng hợp: database có sẵn dữ liệu mẫu

Cả nhóm cần một MySQL giống hệt nhau, bật lên là có sẵn bảng và dữ liệu. Image `mysql` có một quy ước rất tiện: lần khởi tạo **đầu tiên**, nó tự chạy mọi file `.sql` trong thư mục `/docker-entrypoint-initdb.d`.

Kết hợp cả hai loại gắn: file SQL dùng **bind mount chỉ đọc**, dữ liệu dùng **volume**.

File `db/init.sql`:

```sql
SET NAMES utf8mb4;      -- báo cho MySQL biết file này viết bằng UTF-8

CREATE TABLE dishes (
    id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    price INT NOT NULL
) CHARACTER SET utf8mb4;

INSERT INTO dishes VALUES (1, 'Phở bò', 45000), (2, 'Phở gà', 40000);
```

```bash
docker run -d --name pho-db \
  -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=pho \
  -v pho-data:/var/lib/mysql \
  -v "$(pwd)/db:/docker-entrypoint-initdb.d:ro" \
  mysql:8.4
```

![Container MySQL gắn hai chỗ: thư mục db chỉ đọc chứa file SQL mẫu, và volume pho-data chứa dữ liệu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/04-seed-db.png)

Chờ khởi động xong rồi xem:

```console
$ docker exec pho-db mysql -uroot -psecret --default-character-set=utf8mb4 pho -e "SELECT * FROM dishes;"
id	name	price
1	Phở bò	45000
2	Phở gà	40000
```

Đưa file `init.sql` lên Git, ai tải về cũng có đúng database này.

> [!WARNING]
> **Đừng quên dòng `SET NAMES utf8mb4;`** ở đầu file. Thiếu nó, chữ có dấu bị lưu sai ngay từ đầu: "Phở bò" sẽ thành "Phá»Ÿ bÃ²". Lúc đó phải thêm dòng này, xóa volume rồi tạo lại.

**Sửa `init.sql` rồi chạy lại, sao không thấy đổi?** Vì file chỉ được chạy khi volume **còn trống**. Volume `pho-data` đã có dữ liệu thì MySQL bỏ qua. Muốn làm lại từ đầu, chấp nhận mất dữ liệu:

```console
$ docker rm -f pho-db
pho-db
$ docker volume rm pho-data
pho-data
```

---

## 9. Đoán kết quả

### 9.1. Mỗi loại một số phận

```bash
docker run -d --name x -v kho:/a -v ./may:/b nginx
docker exec x touch /a/1.txt /b/2.txt /tmp/3.txt
docker rm -f x
```

Ba file `1.txt`, `2.txt`, `3.txt`, file nào còn?

<details>
<summary><b>Xem đáp án</b></summary>

`1.txt` còn trong volume `kho`. `2.txt` còn trong thư mục `may` trên máy bạn. `3.txt` nằm ở lớp ghi nên **mất**.

</details>

### 9.2. Sửa file rồi mà trang không đổi

```bash
docker run -d -p 8080:80 -v site:/usr/share/nginx/html nginx
```

Bạn sửa `site/index.html` trên máy, tải lại trang nhưng vẫn thấy "Welcome to nginx!". Vì sao?

<details>
<summary><b>Xem đáp án</b></summary>

`site` không có `./` nên là **volume** tên `site`. Volume mới, còn trống, nên được chép trang chào mặc định vào. Thư mục `site` trên máy bạn không liên quan gì. Sửa thành `-v ./site:/usr/share/nginx/html`.

</details>

### 9.3. Xóa có được không?

```bash
docker run -d --name db -e MYSQL_ROOT_PASSWORD=secret -v db-data:/var/lib/mysql mysql:8.4
docker stop db
docker volume rm db-data
```

<details>
<summary><b>Xem đáp án</b></summary>

```console
$ docker volume rm db-data
Error response from daemon: remove db-data: volume is in use - [57baf021875d34706c32d56cc58b7bd84455f510d2b1f6f4d92ed3e3827e2c72]
```

Không được. Container đã dừng vẫn còn "giữ chỗ" volume (*volume is in use*). Phải `docker rm db` trước.

</details>

---

## 10. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | Chạy database mà không gắn volume | Xóa container là mất. Luôn có `-v ten:/var/lib/mysql` |
| 2 | Gắn sai đường dẫn **trong** container | Dữ liệu vẫn nằm ở lớp ghi. Xem đúng đường dẫn trên trang Docker Hub của image |
| 3 | Quên `./` trước tên thư mục | Thành volume có tên. Viết `./site` |
| 4 | Gõ sai tên thư mục, container thấy trống | `-v` tự tạo thư mục trống. Kiểm tra lại, hoặc dùng `--mount` |
| 5 | Gắn thư mục đè lên chỗ có sẵn file | File cũ bị che. Gắn từng file, hoặc gắn chỗ khác |
| 6 | Sửa `init.sql` mà không có tác dụng | Chỉ chạy khi volume trống |
| 7 | Tiếng Việt nạp từ `init.sql` bị vỡ chữ | Thêm `SET NAMES utf8mb4;` ở đầu file, xóa volume, tạo lại |
| 8 | File do container tạo ra không xóa được trên Linux | File thuộc về `root`. Thêm `--user` |
| 9 | Hai container MySQL gắn chung một volume | Hỏng dữ liệu. Mỗi database một volume |
| 10 | Nén volume khi database đang chạy | Bản sao có thể dở dang. Dừng trước, hoặc dùng `mysqldump` |
| 11 | Dùng Git Bash trên Windows, đường dẫn bị đổi lung tung | Git Bash tự sửa đường dẫn. Dùng PowerShell |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **Lớp ghi** mất theo container. **Volume** và **bind mount** thì còn.
> - Bên trái dấu hai chấm là **tên** thì là volume, là **đường dẫn** thì là bind mount.
> - **Database dùng volume. Code và cấu hình dùng bind mount**, chỉ cần đọc thì thêm `:ro`.
> - Bind mount **che** nội dung có sẵn. Volume trống thì **được chép** nội dung vào.
> - Volume không phải là sao lưu. Sao lưu là có bản chép ở chỗ khác, và đã thử khôi phục.
> - `docker volume rm` và `docker volume prune -a` xóa vĩnh viễn, không hỏi lại.

| Muốn | Lệnh |
| :--- | :--- |
| Gắn volume | `docker run -v db-data:/var/lib/mysql ...` |
| Gắn thư mục, chỉ đọc | `docker run -v ./site:/usr/share/nginx/html:ro ...` |
| Xem các volume | `docker volume ls` |
| Xem chi tiết | `docker volume inspect db-data` |
| Xuất database | `docker exec db mysqldump -uroot -psecret -r /tmp/a.sql shop` |
| Xóa container cùng volume không tên | `docker rm -f -v db` |

**Trả lời phỏng vấn trong 30 giây:** *"Dữ liệu ghi trong container sẽ mất khi xóa container, nên em để ở ngoài. Với database em dùng volume có tên vì Docker quản lý, nhanh và không vướng quyền file. Lúc phát triển em dùng bind mount để sửa code trên máy là container thấy ngay, còn file cấu hình thì gắn chỉ đọc. Volume không thay được sao lưu, nên em xuất định kỳ bằng mysqldump và thử khôi phục."*

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự gõ trước, bí quá 10 phút thì mở gợi ý. Xong mỗi bài nhớ xóa container và volume đã tạo.

### 12.1. Dễ: Nhật ký không mất

Dùng volume tên `diary`. Chạy một container ghi dòng `ngay 1` vào `/data/diary.txt`, một container **khác** ghi thêm `ngay 2`, rồi một container thứ ba đọc cả file.

<details>
<summary><b>Gợi ý</b></summary>

Ghi thêm vào cuối file dùng `>>`. Nhớ bọc bằng `bash -c "..."` để dấu `>>` được hiểu bên trong container.

</details>

<details>
<summary><b>Lời giải</b></summary>

```console
$ docker run --rm -v diary:/data ubuntu:24.04 bash -c "echo 'ngay 1' >> /data/diary.txt"
$ docker run --rm -v diary:/data ubuntu:24.04 bash -c "echo 'ngay 2' >> /data/diary.txt"
$ docker run --rm -v diary:/data ubuntu:24.04 cat /data/diary.txt
ngay 1
ngay 2
$ docker volume rm diary
diary
```

Ba container, không cái nào còn sống, mà cuốn nhật ký vẫn đủ hai dòng.

</details>

### 12.2. Vừa: Thay cấu hình nginx

Tạo file `nginx.conf` riêng để mọi địa chỉ đều trả về dòng chữ `Tam nghi, mai ban tiep`. Gắn nó vào container **chỉ đọc**, đúng một file, không đè cả thư mục.

<details>
<summary><b>Gợi ý</b></summary>

File cấu hình trang web của nginx nằm ở `/etc/nginx/conf.d/default.conf`. Trong khối `location /` dùng `return 200 "..."`. Bind mount gắn được cả **một file**, không nhất thiết là thư mục.

</details>

<details>
<summary><b>Lời giải</b></summary>

```nginx
server {
    listen 80;
    location / {
        default_type text/plain;
        return 200 "Tam nghi, mai ban tiep\n";
    }
}
```

Lưu thành `closed.conf`, rồi:

```console
$ docker run -d --name closed -p 8080:80 -v "$(pwd)/closed.conf:/etc/nginx/conf.d/default.conf:ro" nginx
46d502af910cd9d63f46525be5abbd527bfba0f98a2df2c393bdd7828b8d13e3
```

```console
$ curl -s localhost:8080/bat-ky-trang-nao
Tam nghi, mai ban tiep
$ docker rm -f closed
closed
```

Sửa file cấu hình rồi thì phải `docker restart closed`: container thấy file mới ngay, nhưng nginx chỉ đọc cấu hình lúc khởi động.

</details>

### 12.3. Khó: Chuyển nhà cho dữ liệu

Volume `old-data` đang chứa file. Hãy chép **toàn bộ** sang volume mới `new-data`, mà không tạo file nào trên máy bạn. Sau đó chứng minh hai bên giống nhau.

<details>
<summary><b>Gợi ý</b></summary>

Một container gắn được **nhiều** volume cùng lúc, ở hai đường dẫn khác nhau. Lệnh `cp -a` chép cả thư mục và giữ nguyên quyền file. Lệnh `diff -r` so hai thư mục.

</details>

<details>
<summary><b>Lời giải</b></summary>

```console
$ docker run --rm -v old-data:/from:ro -v new-data:/to ubuntu:24.04 cp -a /from/. /to/
$ docker run --rm -v old-data:/from:ro -v new-data:/to:ro ubuntu:24.04 bash -c "diff -r /from /to && echo giong nhau"
giong nhau
```

`diff -r` không in gì nghĩa là không có khác biệt. Volume cũ gắn `:ro` để lỡ gõ ngược cũng không hỏng bản gốc. Docker không có lệnh đổi tên volume, nên đây cũng là cách người ta dùng để "đổi tên".

</details>

---

## 13. Câu hỏi ôn tập

### Ba chỗ chứa dữ liệu

<details>
<summary><b>Câu 1:</b> Kể ba chỗ container có thể ghi dữ liệu.</summary>

Lớp ghi bên trong container, volume, và bind mount (thư mục trên máy bạn).

</details>

<details>
<summary><b>Câu 2:</b> Chỗ nào mất dữ liệu khi xóa container?</summary>

Lớp ghi. Volume có tên và bind mount thì còn. Vì vậy trước khi `docker rm`, hãy hỏi: dữ liệu mình cần đang nằm ở đâu?

</details>

<details>
<summary><b>Câu 3:</b> Volume là gì?</summary>

Là chỗ chứa dữ liệu do Docker quản lý, nằm ngoài container. Xem danh sách bằng `docker volume ls`. Nó sống cho tới khi bạn xóa bằng `docker volume rm`.

</details>

<details>
<summary><b>Câu 4:</b> Bind mount là gì?</summary>

Là gắn thẳng một thư mục hoặc file trên máy bạn vào container. Hai bên nhìn vào cùng một file.

</details>

<details>
<summary><b>Câu 5:</b> Nhìn <code>-v abc:/x</code> và <code>-v ./abc:/x</code>, phân biệt thế nào?</summary>

Bên trái là tên `abc` thì là volume. Bên trái là đường dẫn `./abc` thì là bind mount.

</details>

<details>
<summary><b>Câu 6:</b> Database nên dùng loại nào? Code đang viết nên dùng loại nào?</summary>

Database dùng volume. Code đang viết dùng bind mount. Volume nhanh và không vướng quyền truy cập file của Windows. Bind mount thì để sửa trong IDE là container thấy ngay.

</details>

### Volume

<details>
<summary><b>Câu 7:</b> Có bắt buộc phải <code>docker volume create</code> trước khi dùng không?</summary>

Không. Gắn một volume chưa có thì Docker tự tạo. Tiện, nhưng gõ sai tên thì cũng sinh ra một volume mới trống không, trông như bị mất dữ liệu.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao trên Windows không thấy thư mục của volume bằng File Explorer?</summary>

Nó nằm trong Linux nhỏ mà Docker Desktop đang chạy. Muốn xem bên trong thì dùng một container: `docker run --rm -v db-data:/x ubuntu:24.04 ls /x`, hoặc mở mục Volumes trong Docker Desktop.

</details>

<details>
<summary><b>Câu 9:</b> Hai container có gắn chung một volume được không?</summary>

Được, và thấy file của nhau. Nhưng không cho hai database dùng chung một volume.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao không cho hai MySQL dùng chung một volume?</summary>

Mỗi bên tưởng mình là chủ duy nhất của các file dữ liệu, cùng ghi vào sẽ làm hỏng.

</details>

<details>
<summary><b>Câu 11:</b> Volume không tên sinh ra từ đâu?</summary>

Từ những image có khai báo volume sẵn, như `mysql`, khi bạn chạy mà không đặt tên volume.

</details>

<details>
<summary><b>Câu 12:</b> <code>docker rm -v</code> khác <code>docker rm</code> ở điểm nào?</summary>

Nó xóa luôn các volume không tên đi kèm container. Volume có tên thì vẫn giữ.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao <code>docker volume rm</code> báo volume đang được dùng dù container đã dừng?</summary>

Container đã dừng vẫn giữ chỗ volume đó. Phải xóa container trước.

</details>

### Bind mount

<details>
<summary><b>Câu 14:</b> Sửa file trên máy thì container có cần khởi động lại để thấy không?</summary>

Không, thấy ngay. Nhưng chương trình chỉ đọc file lúc khởi động, như cấu hình nginx, thì phải khởi động lại nó.

</details>

<details>
<summary><b>Câu 15:</b> <code>:ro</code> ở cuối tùy chọn <code>-v</code> nghĩa là gì?</summary>

Chỉ đọc: container không sửa, không xóa được file đó. Hợp với file cấu hình và mật khẩu: chương trình chỉ cần đọc, có bị chiếm quyền cũng không sửa được.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao bind mount có thể nguy hiểm?</summary>

Container sửa hoặc xóa file là file thật trên máy bạn thay đổi theo.

</details>

<details>
<summary><b>Câu 17:</b> Gắn một thư mục trống đè lên chỗ image có sẵn file thì sao?</summary>

File có sẵn bị che đi, container thấy thư mục trống. File gốc trong image không mất.

</details>

<details>
<summary><b>Câu 18:</b> Gắn một volume trống vào chỗ image có sẵn file thì sao?</summary>

Docker chép nội dung có sẵn vào volume, nên vẫn thấy file. Chỉ xảy ra với volume **trống**, và không áp dụng cho bind mount. Đây là chỗ hai loại khác nhau rõ nhất.

</details>

<details>
<summary><b>Câu 19:</b> Gõ sai tên thư mục trong <code>-v</code> thì Docker làm gì?</summary>

Tự tạo một thư mục trống với tên sai đó rồi gắn vào, không báo lỗi.

</details>

<details>
<summary><b>Câu 20:</b> <code>--mount</code> hơn <code>-v</code> ở điểm nào?</summary>

Viết rõ từng phần, và báo lỗi khi thư mục nguồn không tồn tại.

</details>

<details>
<summary><b>Câu 21:</b> Trên Linux, file do container tạo ra thuộc về <code>root</code> thì xử lý thế nào?</summary>

Chạy container với `--user "$(id -u):$(id -g)"`. Hai lệnh `id` lấy đúng mã người dùng và mã nhóm của bạn. File lỡ tạo rồi thì đổi chủ bằng `sudo chown -R $USER thư-mục`.

</details>

### Sao lưu

<details>
<summary><b>Câu 22:</b> Vì sao nói volume không phải là sao lưu?</summary>

Ổ đĩa hỏng hoặc lỡ xóa volume là mất. Sao lưu phải là bản chép ở chỗ khác.

</details>

<details>
<summary><b>Câu 23:</b> Xuất một database MySQL trong container ra file SQL bằng công cụ nào?</summary>

`mysqldump`, chạy bằng `docker exec`, rồi lấy file ra bằng `docker cp`.

</details>

<details>
<summary><b>Câu 24:</b> Khi nén cả volume của database bằng <code>tar</code>, vì sao nên dừng database trước?</summary>

Để file dữ liệu không bị thay đổi giữa lúc nén, tránh bản sao dở dang.

</details>

<details>
<summary><b>Câu 25:</b> Ưu điểm của file SQL so với nén volume là gì?</summary>

Không phải dừng database, đọc được, và thường nạp được vào phiên bản khác.

</details>

<details>
<summary><b>Câu 26:</b> Làm sao biết bản sao lưu dùng được?</summary>

Thử khôi phục nó vào một container mới và kiểm tra dữ liệu. Bản sao lưu chưa từng thử khôi phục thì coi như chưa có. Nên tập làm việc này trước khi có sự cố.

</details>

### Vận dụng

<details>
<summary><b>Câu 27:</b> File trong <code>/docker-entrypoint-initdb.d</code> của image <code>mysql</code> được chạy khi nào?</summary>

Chỉ ở lần khởi tạo đầu tiên, khi thư mục dữ liệu còn trống. Các file `.sql` và `.sh` chạy theo thứ tự tên, nên hay đặt `01-schema.sql`, `02-data.sql`.

</details>

<details>
<summary><b>Câu 28:</b> Sửa <code>init.sql</code> rồi chạy lại container mà dữ liệu không đổi, vì sao?</summary>

Volume đã có dữ liệu nên MySQL bỏ qua file khởi tạo. Phải xóa volume nếu muốn làm lại từ đầu.

</details>

<details>
<summary><b>Câu 29:</b> Muốn biên dịch Java mà không cài JDK thì làm thế nào?</summary>

Gắn thư mục code vào container có JDK bằng bind mount, rồi chạy `javac` trong đó.

</details>

<details>
<summary><b>Câu 30:</b> Muốn đổi tên một volume thì làm sao?</summary>

Docker không có lệnh đổi tên. Tạo volume mới rồi dùng một container gắn cả hai để chép sang.

</details>

---

| [« Bài 3: Image và Dockerfile](./03-images-and-dockerfile.md) | [Về đầu trang](#bài-4-lưu-giữ-dữ-liệu-volumes-and-bind-mounts) | [Bài 5: Mạng »](./05-networks.md) |
| :--- | :---: | ---: |
