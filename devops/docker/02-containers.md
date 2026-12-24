# Bài 2: Làm việc với container (Containers)

> **Docker · Bài 2**
>
> Bài 1 bạn đã chạy được container. Bài này học cách **làm chủ** nó: xem nó đang làm gì, vào bên trong, truyền mật khẩu, tìm hiểu vì sao nó tự tắt, và dọn dẹp cho sạch. Cuối bài bạn có một MySQL chạy bằng Docker để luyện SQL, không cần cài MySQL lên máy.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể được vòng đời của một container, từ lúc tạo tới lúc xóa
- [x] Đọc hiểu một lệnh `docker run` dài
- [x] Xem log, vào bên trong container để kiểm tra
- [x] Tự tìm ra nguyên nhân khi container vừa chạy đã tắt
- [x] Chạy MySQL bằng Docker, và biết khi nào dữ liệu bị mất

**Bản đồ bài học:**

```mermaid
mindmap
  root((Container))
    Vòng đời
      run
      stop và start
      rm
    Quan sát
      ps
      logs
      stats
      inspect
    Đi vào trong
      exec
      cp
    Cấu hình
      Cổng
      Biến môi trường
      Tài nguyên
    Cẩn thận
      Tự tắt
      Mất dữ liệu
      Đầy ổ đĩa
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở **hai cửa sổ** dòng lệnh. Một bên chạy lệnh, một bên xem log bằng `docker logs -f`. Thấy hai bên phản ứng với nhau thì nhớ rất lâu.
> 2. Khi dạy, cố tình cho cả lớp chạy một container bị lỗi (thiếu mật khẩu ở mục 6), rồi để các bạn tự tìm nguyên nhân bằng `docker ps -a` và `docker logs`.
> 3. Học thuộc một câu: **container có chuyện thì xem log trước, đoán sau**.

> [!NOTE]
> **Kiến thức cần có trước:** đã cài Docker và chạy được `hello-world` ([bài 1](./01-overview.md)). Biết vài câu SQL thì phần ví dụ tổng hợp sẽ dễ hơn.
>
> **Cách đọc khung lệnh:** dòng bắt đầu bằng `$` là lệnh bạn gõ (**không gõ dấu `$`**), các dòng còn lại là kết quả máy in ra. Dấu `...` là phần đã lược bớt.
>
> **Môi trường:** các kết quả chạy trên Docker Engine 29. Mã ID, giờ giấc trên máy bạn sẽ khác.
>
> **Dùng PowerShell trên Windows:** dấu `\` ở cuối dòng nghĩa là "lệnh còn tiếp ở dòng sau". PowerShell không hiểu dấu này, hãy viết cả lệnh trên **một dòng** (bỏ các dấu `\`).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vòng đời của một container](#1-vòng-đời-của-một-container)
2. [Đọc hiểu lệnh docker run](#2-đọc-hiểu-lệnh-docker-run)
3. [Xem container đang làm gì](#3-xem-container-đang-làm-gì)
4. [Vào bên trong container](#4-vào-bên-trong-container)
5. [Cổng: nhiều container, nhiều cửa](#5-cổng-nhiều-container-nhiều-cửa)
6. [Biến môi trường: chạy MySQL](#6-biến-môi-trường-chạy-mysql)
7. [Vì sao container tự tắt?](#7-vì-sao-container-tự-tắt)
8. [Xóa container là mất dữ liệu](#8-xóa-container-là-mất-dữ-liệu)
9. [Dọn dẹp ổ đĩa](#9-dọn-dẹp-ổ-đĩa)
10. [Giới hạn tài nguyên và tự khởi động lại](#10-giới-hạn-tài-nguyên-và-tự-khởi-động-lại)
11. [Ví dụ tổng hợp: phòng tập SQL](#11-ví-dụ-tổng-hợp-phòng-tập-sql)
12. [Đoán kết quả](#12-đoán-kết-quả)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Ở [bài 1](./01-overview.md#câu-chuyện-mở-đầu), An có một mẫu xe phở và đẩy đi đâu bán cũng được. Giờ An làm ăn lớn, có ba xe bán ở ba góc phố. Mỗi ngày An phải trả lời những câu hỏi rất đời thường:

- Xe nào đang bán, xe nào đã nghỉ?
- Xe số 2 sao không có khách? Mở sổ ghi chép ra xem.
- Cần vào trong xe kiểm tra nồi nước dùng.
- Xe cũ không dùng nữa thì dẹp đi cho đỡ chật chỗ.

![An quản lý ba xe phở: xem xe nào đang bán, đọc sổ ghi chép, vào trong xe kiểm tra, dẹp xe cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/02-story.png)

Mỗi câu hỏi ứng với một lệnh Docker: `docker ps`, `docker logs`, `docker exec`, `docker rm`. Bài này đi qua từng lệnh.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Tiến trình (process)** | Một chương trình đang chạy | Người đứng bếp trong xe |
| **Tiến trình chính** | Chương trình mà container sinh ra để chạy | Người bán. Người bán về thì xe đóng cửa |
| **Log** | Những dòng chữ chương trình in ra khi chạy | Sổ ghi chép trong ngày |
| **Biến môi trường** | Thông tin đưa vào cho chương trình lúc khởi động | Tờ dặn dò dán trước giờ mở bán |
| **Mã thoát (exit code)** | Con số chương trình để lại khi kết thúc. 0 là ổn | Lý do ghi trên tờ báo nghỉ |
| **Volume** | Chỗ chứa dữ liệu nằm ngoài container | Két sắt để ở nhà, không để trên xe |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 5, 6 | Chạy, theo dõi và cấu hình được container, có MySQL để dùng |
| **Lần hai** | 7, 8, 9, 11 | Tự tìm lỗi khi container tắt, không mất dữ liệu, không đầy ổ đĩa |
| **Khi ôn phỏng vấn** | 10 | Giới hạn tài nguyên, tự khởi động lại |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vòng đời của một container

![Vòng đời container: từ image tạo ra, chạy, dừng, chạy lại, cuối cùng bị xóa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/02-lifecycle.png)

Chạy thử trọn vòng đời với nginx:

```console
$ docker run -d --name web -p 8080:80 nginx
2c63f8fbf9b614ce5627e6a3928be7d1cf3d45b42274fb5c11a5bf594fb2cff1
$ docker stop web
web
$ docker ps -a --format "table {{.Names}}\t{{.Status}}"
NAMES     STATUS
web       Exited (0) Less than a second ago
$ docker start web
web
$ docker ps -a --format "table {{.Names}}\t{{.Status}}"
NAMES     STATUS
web       Up Less than a second
```

Hai điều dễ nhầm:

| Lệnh | Làm gì | Container cũ hay mới? |
| :--- | :--- | :--- |
| `docker run` | **Tạo** một container rồi chạy | Luôn là container **mới** |
| `docker start` | Chạy lại container **đã dừng** | Container **cũ**, dữ liệu bên trong còn nguyên |

> `docker stop` giống tắt máy tính: dữ liệu vẫn còn. `docker rm` giống vứt máy tính đi.

Vì `docker run` luôn tạo mới, chạy hai lần với cùng một tên sẽ báo lỗi:

```console
$ docker run -d --name web -p 8080:80 nginx
docker: Error response from daemon: Conflict. The container name "/web" is already in use by container "2c63f8fbf9b614ce5627e6a3928be7d1cf3d45b42274fb5c11a5bf594fb2cff1". You have to remove (or rename) that container to be able to reuse that name.

Run 'docker run --help' for more information
```

*The container name "/web" is already in use*: tên này có người dùng rồi. Muốn chạy lại cái cũ thì `docker start web`. Muốn làm mới thì `docker rm -f web` trước (`-f` là dừng và xóa luôn).

---

## 2. Đọc hiểu lệnh docker run

```text
docker run  -d --name web -p 8080:80    nginx        (lệnh khác, nếu có)
            └── tùy chọn cho Docker ──┘ └ image ┘    └ gửi vào trong container ┘
```

**Thứ tự là bắt buộc:** tùy chọn, rồi image, rồi lệnh.

| Tùy chọn | Nghĩa | Dùng khi |
| :--- | :--- | :--- |
| `-d` | Chạy ngầm | Web, database |
| `-it` | Mở bàn phím nối vào container | Muốn gõ lệnh bên trong |
| `--rm` | Tự xóa container khi dừng | Chạy thử một lần |
| `--name web` | Đặt tên | Gần như luôn luôn, cho dễ gọi |
| `-p 8080:80` | Mở cổng, `NGOÀI:TRONG` | Cần truy cập từ bên ngoài |
| `-e KEY=VALUE` | Đưa biến môi trường vào | Mật khẩu, cấu hình |

**Phần lệnh ở cuối** thay thế việc mà image định làm. Cùng image `ubuntu`, ba lệnh khác nhau cho ba kết quả:

```console
$ docker run --rm ubuntu:24.04 echo "xin chao"
xin chao
$ docker run --rm ubuntu:24.04 date +%Y
2026
$ docker run --rm ubuntu:24.04 cat /etc/os-release | head -1
PRETTY_NAME="Ubuntu 24.04 LTS"
```

Còn muốn vào hẳn bên trong, gõ lệnh như đang ngồi trước một máy Ubuntu thì thêm `-it` và chạy `bash`:

```bash
docker run -it --rm --name lab ubuntu:24.04 bash
```

```text
root@adca214a75af:/# whoami
root
root@adca214a75af:/# echo "hello" > /tmp/note.txt
root@adca214a75af:/# cat /tmp/note.txt
hello
root@adca214a75af:/# exit
exit
```

Dấu nhắc đổi thành `root@...:/#` nghĩa là bạn đang ở **bên trong** container. Gõ `exit` để ra ngoài. Vì có `--rm`, container và cả file `note.txt` biến mất ngay lúc đó.

---

## 3. Xem container đang làm gì

### 3.1. docker logs: đọc sổ ghi chép

Mở trình duyệt vào `localhost:8080`, rồi vào thử `localhost:8080/abc` (trang không tồn tại). Xem log:

```console
$ docker logs --tail 3 web
172.17.0.1 - - [23/Dec/2026:10:12:34 +0000] "GET / HTTP/1.1" 200 121 "-" "curl/8.5.0" "-"
172.17.0.1 - - [23/Dec/2026:10:12:34 +0000] "GET /abc HTTP/1.1" 404 162 "-" "curl/8.5.0" "-"
2026/12/23 10:12:34 [error] 21#21: *2 open() "/usr/share/nginx/html/abc" failed (2: No such file or directory), client: 172.17.0.1, server: localhost, request: "GET /abc HTTP/1.1", host: "localhost:8080"
```

Mỗi lượt truy cập là một dòng. Số **200** là thành công, **404** là không tìm thấy trang. nginx còn ghi thêm một dòng `[error]` nói rõ nó đã tìm file nào mà không có.

| Lệnh | Nghĩa |
| :--- | :--- |
| `docker logs web` | In toàn bộ log |
| `docker logs --tail 20 web` | Chỉ 20 dòng cuối |
| `docker logs -f web` | Đứng xem liên tục, có dòng mới là hiện. `Ctrl + C` để thoát, container vẫn chạy |

> [!IMPORTANT]
> `docker logs` xem được cả container **đã dừng**. Container chết thì log là nơi đầu tiên phải xem.

### 3.2. docker stats: ăn hết bao nhiêu?

```console
$ docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
NAME      CPU %     MEM USAGE / LIMIT
web       0.00%     3.117MiB / 7.835GiB
```

Bỏ `--no-stream` thì bảng tự cập nhật liên tục, giống Task Manager.

### 3.3. docker inspect: hồ sơ đầy đủ

`docker inspect web` in ra mọi thông tin của container, dài hàng trăm dòng. Thường chỉ cần lọc một mục:

```console
$ docker inspect -f "{{.State.Status}}" web
running
$ docker inspect -f "{{.Config.Image}}" web
nginx
```

Phần trong `{{ }}` là đường đi tới một mục của hồ sơ, đọc như gọi thuộc tính trong Java: vào `State` rồi lấy `Status`. Không nhớ tên mục thì cứ gõ `docker inspect web` rồi kéo lên xem. Vài mục hay cần nhất:

| Muốn biết | Lệnh |
| :--- | :--- |
| Mã thoát của lần chạy cuối | `docker inspect -f "{{.State.ExitCode}}" web` |
| Có bị tắt vì hết RAM không | `docker inspect -f "{{.State.OOMKilled}}" web` |
| Các biến môi trường đã truyền vào | `docker inspect -f "{{.Config.Env}}" web` |
| Các volume và thư mục đang gắn | `docker inspect -f "{{json .Mounts}}" web` |

---

## 4. Vào bên trong container

### 4.1. docker exec

`docker exec` chạy **thêm** một lệnh trong container **đang chạy**:

```console
$ docker exec web ls /usr/share/nginx/html
index.html
$ docker exec web cat /etc/nginx/conf.d/default.conf
server {
    listen       80;
    server_name  localhost;
    location / {
        root   /usr/share/nginx/html;
        index  index.html index.htm;
    }
}
```

Muốn vào ở lại lâu thì chạy `bash` với `-it`:

```bash
docker exec -it web bash
```

```text
root@2c63f8fbf9b6:/# cd /usr/share/nginx/html
root@2c63f8fbf9b6:/usr/share/nginx/html# echo "Xin chao, toi la An" > index.html
root@2c63f8fbf9b6:/usr/share/nginx/html# exit
exit
```
```console
$ curl -s localhost:8080
Xin chao, toi la An
```

Trang web đổi ngay. `exit` chỉ thoát khỏi `bash`, còn nginx vẫn chạy tiếp.

> Image nhỏ gọn (tag có chữ `alpine`) thường không có `bash`. Khi đó dùng `docker exec -it web sh`.

### 4.2. run hay exec?

![docker run tạo một container mới, docker exec đi vào container đang chạy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/02-run-vs-exec.png)

| | `docker run` | `docker exec` |
| :--- | :--- | :--- |
| Viết gì sau nó | Tên **image** | Tên **container** |
| Kết quả | Một container mới | Thêm một lệnh trong container đang có |
| Container đã dừng | Không liên quan | Báo lỗi, vì không còn gì để vào |

### 4.3. docker cp: chép file qua lại

Trên máy bạn có file `index.html`. Chép vào container, rồi thử chép ngược ra:

```console
$ docker cp index.html web:/usr/share/nginx/html/index.html
$ curl -s localhost:8080
<h1>Tiem pho cua An</h1>
$ docker cp web:/etc/nginx/nginx.conf ./nginx.conf
```

Phía container luôn viết theo kiểu `tên-container:đường-dẫn`.

> [!WARNING]
> Sửa trực tiếp trong container chỉ hợp để **thử nhanh**. Xóa container là mất hết những gì đã sửa. Muốn thay đổi lâu dài thì phải đóng gói vào image ([bài 3](./03-images-and-dockerfile.md)).

---

## 5. Cổng: nhiều container, nhiều cửa

Hai container **không thể** dùng chung một cổng bên ngoài. `web` đang giữ cổng 8080, thử cho container khác dùng lại:

```console
$ docker run -d --name web2 -p 8080:80 nginx
3673e81bc6ffe761c9e7fbc8d91f4574da59326b14ab20827d3a34966af55520
docker: Error response from daemon: failed to set up container networking: driver failed programming external connectivity on endpoint web2 (cf61176159980ea6013c184ba68678dddfdff22da34057c93adddf90722b747b): Bind for 0.0.0.0:8080 failed: port is already allocated

Run 'docker run --help' for more information
```

*port is already allocated*: cổng 8080 đã có người giữ. Chỉ cần đổi số **bên trái**:

```console
$ docker rm -f web2
web2
$ docker run -d --name web2 -p 8081:80 nginx
5a2f149c6d4b50bb82c0de362b35ce964cef2354dcfdef9df7559b2550433ecf
$ docker port web2
80/tcp -> 0.0.0.0:8081
```

![Hai container cùng nghe cổng 80 bên trong, nhưng phải dùng hai cổng khác nhau bên ngoài](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/02-ports.png)

Vì sao phải `docker rm` trước? Lần chạy lỗi vừa rồi đã kịp **tạo** container `web2`, chỉ là chưa chạy được. Tên `web2` vì thế đã bị chiếm.

> [!CAUTION]
> `-p 8080:80` mở cổng cho **mọi máy** nối được tới máy bạn. Chỉ muốn dùng một mình thì viết `-p 127.0.0.1:8080:80`. Với database, nên viết như vậy.

---

## 6. Biến môi trường: chạy MySQL

### 6.1. Thiếu mật khẩu thì sao?

Cùng một image MySQL mà mỗi người một mật khẩu, làm sao đưa mật khẩu vào? Trước hết, cứ chạy thử mà không đưa gì cả:

```console
$ docker run -d --name db mysql:8.4
5a6ee88cfcf6407908319d13176760fd33239fadb49664040bed0f8f3b86a7b7
```

Có mã ID, trông như thành công. Nhưng nhìn kỹ:

```console
$ docker ps --format "table {{.Names}}\t{{.Status}}"
NAMES     STATUS
$ docker ps -a --format "table {{.Names}}\t{{.Status}}"
NAMES     STATUS
db        Exited (1) 2 seconds ago
$ docker logs --tail 5 db
2026-12-23 10:12:37+00:00 [ERROR] [Entrypoint]: Database is uninitialized and password option is not specified
    You need to specify one of the following as an environment variable:
    - MYSQL_ROOT_PASSWORD
    - MYSQL_ALLOW_EMPTY_PASSWORD
    - MYSQL_RANDOM_ROOT_PASSWORD
```

Đây chính là **quy trình tìm lỗi** bạn sẽ dùng cả đời với Docker:

1. `docker ps` không thấy, vậy là nó đã tắt.
2. `docker ps -a` cho biết `Exited (1)`: thoát với mã **khác 0**, tức là có lỗi.
3. `docker logs` nói rõ lý do: chưa khai báo mật khẩu, phải đặt một trong các biến `MYSQL_ROOT_PASSWORD`...

### 6.2. Đưa mật khẩu vào bằng -e

```console
$ docker rm db
db
$ docker run -d --name db -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=school mysql:8.4
2df76ac61329be521f235641575bbfde47a40b0d08546b19ff0f5ae6d25ab6b9
```

![Tờ dặn dò gồm mật khẩu và tên database được đưa vào container lúc khởi động](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/02-env.png)

- `MYSQL_ROOT_PASSWORD`: mật khẩu của tài khoản `root`.
- `MYSQL_DATABASE`: tạo sẵn một database tên `school`.

Tên các biến này do **người làm image** quy định. Muốn biết image nào nhận biến gì thì đọc trang của nó trên Docker Hub, ví dụ [trang của mysql](https://hub.docker.com/_/mysql).

**Chờ khoảng nửa phút** cho MySQL chuẩn bị lần đầu, rồi vào thử:

```bash
docker exec -it db mysql -uroot -psecret
```

```text
Welcome to the MySQL monitor.  Commands end with ; or \g.
...

mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| school             |
| sys                |
+--------------------+
5 rows in set (0.00 sec)

mysql> exit
Bye
```

Bạn vừa có một MySQL đầy đủ mà không cài gì lên máy.

> **Vào ngay thì báo lỗi** `Can't connect to local MySQL server through socket`? Không phải bạn làm sai. MySQL chưa khởi động xong. Xem `docker logs db`, chờ tới dòng `ready for connections` có ghi `port: 3306`. (Lần đầu, MySQL bật một bản tạm có `port: 0` để chuẩn bị, bản đó chưa phải.)

> [!WARNING]
> Mật khẩu `secret` chỉ để học. Ngoài ra, ai chạy được `docker inspect db` đều **đọc được** các biến môi trường. Đừng dùng mật khẩu thật khi luyện tập.

---

## 7. Vì sao container tự tắt?

### 7.1. Quy tắc duy nhất

> [!IMPORTANT]
> Container sống đúng bằng **tiến trình chính** của nó. Tiến trình chính kết thúc, vì bất kỳ lý do gì, thì container dừng.

![Tiến trình chính còn chạy thì container còn sống, tiến trình chính kết thúc thì container dừng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/02-main-process.png)

Thử với image `ubuntu`:

```console
$ docker run -d --name u1 ubuntu:24.04
2454fdbd7148c79f76a3be34bdaa20f876149550b09974d1f782f23e40faff12
```

```console
$ docker ps -a --filter name=u1 --format "table {{.Names}}\t{{.Command}}\t{{.Status}}"
NAMES     COMMAND       STATUS
u1        "/bin/bash"   Exited (0) 1 second ago
```

Container tắt ngay lập tức, mã 0. Tiến trình chính là `bash`. Không có ai gõ phím (thiếu `-it`) nên `bash` thấy hết việc và thoát. **Không có lỗi gì cả**, chỉ là hết việc.

Còn nginx, MySQL thì chạy mãi vì chúng luôn đứng chờ khách, không bao giờ hết việc.

### 7.2. Đọc mã thoát

```console
$ docker run --name e1 ubuntu:24.04 ls /khong-co
ls: cannot access '/khong-co': No such file or directory
$ docker run --name e2 ubuntu:24.04 lss
docker: Error response from daemon: failed to create task for container: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: exec: "lss": executable file not found in $PATH

Run 'docker run --help' for more information
$ docker ps -a --filter name=e1 --filter name=e2 --format "table {{.Names}}\t{{.Status}}"
NAMES     STATUS
e2        Created
e1        Exited (2) Less than a second ago
```

`e1` chạy được `ls` nhưng `ls` không tìm thấy thư mục. `e2` gõ sai tên lệnh nên không có gì để chạy: container được tạo ra mà chưa từng chạy.

| Mã thoát | Nghĩa là | Nên làm gì |
| :---: | :--- | :--- |
| `0` | Xong việc, bình thường | Cần nó chạy mãi thì xem lại tiến trình chính là gì |
| `1`, `2` | Chương trình tự báo lỗi | Xem `docker logs` |
| `127` | Không tìm thấy lệnh | Gõ sai tên, hoặc image không có lệnh đó |
| `137` | Bị ép tắt | Hết RAM, hoặc bị `docker kill`, hoặc `docker stop` chờ quá lâu |
| `143` | Được yêu cầu tắt và đã tắt | Bình thường sau `docker stop` |

### 7.3. docker stop chờ bao lâu?

`docker stop` lịch sự: nó **xin** chương trình dừng, chờ tối đa **10 giây**, không dừng thì mới ép.

```console
$ docker run -d --name slow ubuntu:24.04 sleep 1000
79d1935f968144149533db4d094fd9a010b019113d8d8d38edaf6ff1d96fdd33
$ time docker stop slow
slow

real	0m10.135s
user	0m0.016s
sys	0m0.005s
$ docker ps -a --filter name=slow --format "table {{.Names}}\t{{.Status}}"
NAMES     STATUS
slow      Exited (137) Less than a second ago
```

Lệnh `sleep` không nghe lời xin, nên mất hơn 10 giây rồi bị ép tắt, mã 137. nginx và MySQL thì biết nghe: chúng làm nốt việc dở dang, lưu dữ liệu, rồi tự thoát. Vì vậy với database, hãy dùng `docker stop`, đừng dùng `docker kill`.

---

## 8. Xóa container là mất dữ liệu

### 8.1. Thử cho biết

Container `db` đang chạy. Tạo một bảng và thêm dữ liệu:

```bash
docker exec db mysql -uroot -psecret school \
  -e "CREATE TABLE notes (text VARCHAR(50)); INSERT INTO notes VALUES ('nho mua sua');"
```

**Dừng rồi chạy lại:** dữ liệu còn không?

```console
$ docker stop db
db
$ docker start db
db
$ docker exec db mysql -uroot -psecret school -e "SELECT * FROM notes;"
text
nho mua sua
```

Còn nguyên. Giờ **xóa rồi tạo lại**, đúng lệnh cũ:

```console
$ docker rm -f db
db
$ docker run -d --name db -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=school mysql:8.4
d050719d0e8ce76624ff1a86b74a402f6f7ce29bffd44f23a5fb28f603ecdae4
$ docker exec db mysql -uroot -psecret school -e "SELECT * FROM notes;"
ERROR 1146 (42S02) at line 1: Table 'school.notes' doesn't exist
```

Bảng `notes` không còn. Container mới nhận một chỗ chứa **mới tinh**, dữ liệu cũ không đi theo.

> **Nói cho chính xác:** với nginx, file bạn sửa trong container mất hẳn khi `docker rm`. Riêng image `mysql` thì tự cất dữ liệu vào một volume **không tên**. Xóa container xong, volume đó vẫn nằm lại trên ổ đĩa với một cái tên dài ngẫu nhiên, nhưng container mới không biết để dùng. Lỡ tay thì còn cơ hội cứu, miễn là chưa gõ `docker volume prune`.

![Dừng rồi chạy lại thì dữ liệu còn, xóa rồi tạo lại thì dữ liệu mất, để dữ liệu trong volume thì xóa container vẫn còn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/02-data-loss.png)

### 8.2. Cách giữ dữ liệu: volume

**Volume** là một chỗ chứa do Docker quản lý, nằm **ngoài** container. Thêm `-v TÊN:ĐƯỜNG-DẪN-TRONG-CONTAINER`:

```console
$ docker run -d --name db -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=school -v db-data:/var/lib/mysql mysql:8.4
ddaf3e142748ea091d4078a3971ba2695edcbf818dea0f7f6c5d40e8f3c584e9
```

`/var/lib/mysql` là thư mục MySQL cất dữ liệu. Giờ nó thực chất nằm trong volume `db-data`. Làm lại thí nghiệm cũ:

```console
$ docker exec db mysql -uroot -psecret school \
  -e "CREATE TABLE notes (text VARCHAR(50)); INSERT INTO notes VALUES ('nho mua sua');"
$ docker rm -f db
db
$ docker run -d --name db -e MYSQL_ROOT_PASSWORD=secret -v db-data:/var/lib/mysql mysql:8.4
d8c89d5c577495c4d1744f19b68e31fe95e422ac9b3c370ed1db792986098389
$ docker exec db mysql -uroot -psecret school -e "SELECT * FROM notes;"
text
nho mua sua
```

Container là cái mới, dữ liệu là cái cũ. **Chạy database bằng Docker thì luôn dùng `-v`.** Volume còn nhiều chuyện hay, xem tiếp ở [bài 4](./04-volumes.md).

> [!CAUTION]
> Mật khẩu cũng nằm trong volume. Đã có dữ liệu cũ thì đổi `MYSQL_ROOT_PASSWORD` ở lệnh `docker run` **không có tác dụng**, vì MySQL chỉ đọc biến này ở lần khởi tạo đầu tiên.

---

## 9. Dọn dẹp ổ đĩa

Dùng vài tuần, ổ đĩa đầy dần vì container cũ và image cũ. Xem đang chiếm bao nhiêu:

```console
$ docker system df
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          3         1         480.8MB   22.15MB (4%)
Containers      1         1         32.77kB   0B (0%)
Local Volumes   3         1         408.1MB   204MB (49%)
Build Cache     0         0         0B        0B
```

Cột `RECLAIMABLE` là phần có thể lấy lại.

| Lệnh | Xóa gì | Mức độ an toàn |
| :--- | :--- | :--- |
| `docker container prune` | Mọi container đã dừng | An toàn nếu dữ liệu để trong volume |
| `docker image prune` | Image không có tên | An toàn |
| `docker image prune -a` | Mọi image không có container nào dùng | Khá an toàn, chỉ mất công tải lại hoặc build lại |
| `docker system prune` | Container đã dừng, mạng thừa, image không tên, cache build | Khá an toàn |
| `docker volume prune` | Volume không tên, không ai dùng | Coi chừng, có thể là dữ liệu MySQL quên đặt tên |
| `docker volume rm db-data` | Volume `db-data` | **Mất dữ liệu vĩnh viễn** |

> [!CAUTION]
> Trước khi gõ lệnh nào có chữ `volume` cùng `rm` hoặc `prune`, dừng lại đọc kỹ. Container và image tải lại được, dữ liệu thì không.

---

## 10. Giới hạn tài nguyên và tự khởi động lại

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Mặc định, một container được dùng **hết** RAM và CPU của máy. Một chương trình bị lỗi có thể làm treo cả máy. Hãy đặt trần cho nó:

```bash
docker run -d --name web --memory 256m --cpus 0.5 -p 8080:80 nginx
```

Vượt trần RAM thì Linux tắt chương trình. Thử một lệnh cố tình ăn RAM không ngừng, với trần 50 MB:

```console
$ docker run --name hungry --memory 50m ubuntu:24.04 tail /dev/zero
$ docker inspect -f "OOMKilled={{.State.OOMKilled}} ExitCode={{.State.ExitCode}}" hungry
OOMKilled=true ExitCode=137
```

`OOMKilled=true` (*out of memory*): bị tắt vì hết RAM, mã 137. Gặp mã 137 mà không ai gõ `docker stop` thì đây là nghi phạm số một.

**Tự khởi động lại** khi chương trình bị lỗi hoặc khi máy bật lại:

| Viết | Nghĩa |
| :--- | :--- |
| (không ghi) | Tắt là tắt luôn |
| `--restart on-failure:3` | Chỉ khởi động lại khi có lỗi, tối đa 3 lần |
| `--restart unless-stopped` | Luôn khởi động lại, trừ khi chính bạn đã `docker stop` |

Trên máy chủ, `unless-stopped` là lựa chọn hay dùng (chi tiết ở [bài 8](./08-production-and-troubleshooting.md#1-tự-sống-lại)). Nhưng đừng dùng nó để che lỗi: container cứ vài giây lại khởi động một lần thì phải xem log.

---

## 11. Ví dụ tổng hợp: phòng tập SQL

Ghép mọi thứ đã học: dựng một MySQL để luyện các bài trong [phần Database](../../database/sql/01-fundamentals.md), dữ liệu không mất, hỏng thì làm lại trong một phút.

![Phòng tập SQL: container MySQL, dữ liệu nằm trong volume, cổng 3307 để Workbench nối vào](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/02-sql-lab.png)

**Bước 1:** tạo container.

```console
$ docker run -d --name sql-lab -e MYSQL_ROOT_PASSWORD=secret -p 127.0.0.1:3307:3306 -v sql-lab-data:/var/lib/mysql mysql:8.4
fe0579642200359387587030e56049b4841b23682459685f856549c8deeed3d8
```

Vì sao cổng ngoài là **3307**? Vì nếu máy bạn đã cài MySQL thì nó đang giữ cổng 3306. Và `127.0.0.1` để chỉ máy bạn vào được.

**Bước 2:** tạo file `students.sql` trên máy bạn.

```sql
CREATE DATABASE IF NOT EXISTS lab CHARACTER SET utf8mb4;
USE lab;
DROP TABLE IF EXISTS students;
CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    score DECIMAL(3, 1) NOT NULL
);
INSERT INTO students VALUES (1, 'An', 8.5), (2, 'Bình', 7.0), (3, 'Chi', 9.0);
```

**Bước 3:** chép file vào container, rồi cho MySQL chạy file đó.

```console
$ docker cp students.sql sql-lab:/tmp/students.sql
$ docker exec sql-lab mysql -uroot -psecret --default-character-set=utf8mb4 -e "source /tmp/students.sql"
mysql: [Warning] Using a password on the command line interface can be insecure.
```

`--default-character-set=utf8mb4` để tên có dấu như "Bình" không bị lỗi chữ. Dòng `[Warning]` chỉ nhắc rằng gõ mật khẩu ngay trên lệnh thì người khác có thể nhìn thấy, không phải lỗi.

**Bước 4:** vào luyện tập.

```bash
docker exec -it sql-lab mysql -uroot -psecret --default-character-set=utf8mb4 lab
```

```text
Welcome to the MySQL monitor.  Commands end with ; or \g.
...

mysql> SELECT name, score FROM students WHERE score >= 8 ORDER BY score DESC;
+------+-------+
| name | score |
+------+-------+
| Chi  |   9.0 |
| An   |   8.5 |
+------+-------+
2 rows in set (0.00 sec)

mysql> exit
Bye
```

**Dùng MySQL Workbench** cũng được: Hostname `127.0.0.1`, Port `3307`, Username `root`, Password `secret`.

**Dùng hằng ngày** chỉ cần nhớ hai lệnh:

```bash
docker start sql-lab     # mở phòng tập
docker stop sql-lab      # đóng cửa, dữ liệu vẫn còn
```

---

## 12. Đoán kết quả

### 12.1. Còn hay mất?

```bash
docker run -d --name web nginx
docker exec web touch /tmp/a.txt
docker stop web
docker start web
docker exec web ls /tmp/a.txt
```

File `a.txt` còn không?

<details>
<summary><b>Xem đáp án</b></summary>

```console
$ docker run -d --name web nginx
dcdaa92a3a672610832848965f416935b82ebecae4366eb6fc6dc70f836a2810
$ docker exec web touch /tmp/a.txt
$ docker stop web
web
$ docker start web
web
$ docker exec web ls /tmp/a.txt
/tmp/a.txt
```

**Còn.** `stop` và `start` là trên **cùng một** container. Nếu thay bằng `docker rm` rồi `docker run` thì mất.

</details>

### 12.2. Có mấy container đang chạy?

```bash
docker run -d nginx
docker run -d ubuntu:24.04
docker run --rm ubuntu:24.04 echo hi
```

Sau ba lệnh, `docker ps` hiện mấy dòng? `docker ps -a` hiện mấy dòng?

<details>
<summary><b>Xem đáp án</b></summary>

`docker ps`: **1** (chỉ nginx). `docker ps -a`: **2** (nginx và ubuntu đã dừng).

Container thứ hai tắt ngay vì `bash` không có việc. Container thứ ba có `--rm` nên chạy xong là tự xóa.

</details>

### 12.3. Tùy chọn đi đâu?

```bash
docker run ubuntu:24.04 -it
```

Lệnh này có mở `bash` cho bạn gõ không?

<details>
<summary><b>Xem đáp án</b></summary>

```console
$ docker run --rm ubuntu:24.04 -it
docker: Error response from daemon: failed to create task for container: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: exec: "-it": executable file not found in $PATH

Run 'docker run --help' for more information
```

Không. `-it` đứng **sau** tên image nên Docker tưởng đó là tên một chương trình cần chạy trong container, và không tìm thấy. Phải viết `docker run -it ubuntu:24.04`.

</details>

---

## 13. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | `The container name ... is already in use` | Tên đã có. `docker start` cái cũ, hoặc `docker rm -f` rồi chạy lại |
| 2 | `port is already allocated` | Cổng bên ngoài đã có người dùng. Đổi số bên trái của `-p` |
| 3 | `docker run -d` ra mã ID nên tưởng đã chạy tốt | Xem lại bằng `docker ps`, không thấy thì `docker logs` |
| 4 | `Can't connect to local MySQL server` ngay sau khi chạy | MySQL chưa khởi động xong. Chờ dòng `ready for connections` có `port: 3306` |
| 5 | Container ubuntu chạy xong tắt ngay | Tiến trình chính hết việc. Dùng `-it` để gõ lệnh |
| 6 | Mất dữ liệu sau khi `docker rm` | Dùng volume: `-v db-data:/var/lib/mysql` |
| 7 | Đổi `MYSQL_ROOT_PASSWORD` mà vẫn không vào được | Volume còn giữ mật khẩu cũ |
| 8 | Dùng `docker run` mỗi lần muốn mở lại | Tạo ra cả đống container. Dùng `docker start` |
| 9 | `exec ... is not running` | Container đã dừng, không vào được. `docker start` trước |
| 10 | Viết `-p`, `-e` sau tên image | Tùy chọn phải đứng trước tên image |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - `docker run` luôn **tạo mới**. `docker start` chạy lại cái **cũ**.
> - Thứ tự bắt buộc: `docker run [tùy chọn] IMAGE [lệnh]`.
> - Có chuyện thì đi theo ba bước: `docker ps -a`, đọc mã thoát, `docker logs`.
> - `docker exec -it TÊN bash` để vào trong container đang chạy.
> - Container sống bằng **tiến trình chính**. Tiến trình chính xong là container dừng.
> - `docker stop` giữ dữ liệu, `docker rm` thì mất. Muốn giữ lâu dài phải dùng **volume**.
> - Cấu hình đưa vào bằng biến môi trường `-e`.

| Muốn | Lệnh |
| :--- | :--- |
| Xem container đang chạy / tất cả | `docker ps` / `docker ps -a` |
| Xem log, theo dõi liên tục | `docker logs web` / `docker logs -f web` |
| Vào bên trong | `docker exec -it web bash` |
| Chép file vào | `docker cp a.txt web:/tmp/` |
| Dừng / chạy lại / xóa | `docker stop web` / `docker start web` / `docker rm web` |
| Xóa ngay cả khi đang chạy | `docker rm -f web` |
| Xem tốn RAM, CPU | `docker stats` |
| Xem tốn ổ đĩa | `docker system df` |

**Trả lời phỏng vấn trong 30 giây:** *"Khi container vừa chạy đã tắt, em xem `docker ps -a` để lấy mã thoát rồi đọc `docker logs`. Container sống theo tiến trình chính, nên nó tắt nghĩa là tiến trình đó đã kết thúc: mã 0 là hết việc, mã khác 0 là lỗi, 137 thường là hết bộ nhớ hoặc bị ép tắt. Dữ liệu ghi trong container sẽ mất khi xóa container, nên với database em luôn gắn volume."*

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự gõ trước, bí quá 10 phút thì mở gợi ý. Làm xong mỗi bài hãy `docker rm -f` các container vừa tạo.

### 15.1. Dễ: Trang web của riêng bạn

Chạy một container nginx tên `mysite` ở cổng 9000, rồi đổi trang chủ thành dòng chữ `Hello Docker` **mà không vào bên trong bằng bash**.

<details>
<summary><b>Gợi ý</b></summary>

Có hai cách: tạo file trên máy rồi `docker cp`, hoặc `docker exec` với một lệnh duy nhất.

</details>

<details>
<summary><b>Lời giải</b></summary>

```console
$ docker run -d --name mysite -p 9000:80 nginx
b3389a71d32b2b1bb580cd4176f33312e1c28927074a3da5a1439ffb1a6183c9
$ docker exec mysite bash -c "echo 'Hello Docker' > /usr/share/nginx/html/index.html"
$ curl -s localhost:9000
Hello Docker
```

Phải có `bash -c "..."` vì dấu `>` cần được hiểu **bên trong** container. Không có nó, máy bạn sẽ tưởng bạn muốn ghi ra một file trên máy mình.

</details>

### 15.2. Vừa: Tìm vì sao nó chết

Chạy lệnh sau. Container sẽ tắt. Hãy tìm nguyên nhân và sửa cho nó chạy được.

```bash
docker run -d --name shop -e MYSQL_ROOT_PASSWRD=secret mysql:8.4
```

<details>
<summary><b>Gợi ý</b></summary>

Đi đúng ba bước: `docker ps -a`, đọc mã thoát, `docker logs shop`. Rồi soi lại từng chữ trong lệnh.

</details>

<details>
<summary><b>Lời giải</b></summary>

```console
$ docker ps -a --format "table {{.Names}}\t{{.Status}}"
NAMES     STATUS
shop      Exited (1) 2 seconds ago
$ docker logs --tail 5 shop
2026-12-23 10:13:32+00:00 [ERROR] [Entrypoint]: Database is uninitialized and password option is not specified
    You need to specify one of the following as an environment variable:
    - MYSQL_ROOT_PASSWORD
    - MYSQL_ALLOW_EMPTY_PASSWORD
    - MYSQL_RANDOM_ROOT_PASSWORD
```

Log nói chưa có mật khẩu, dù rõ ràng lệnh có đưa. Nhìn kỹ: `MYSQL_ROOT_PASSWRD` thiếu chữ `O`. Docker **không kiểm tra** tên biến, nó cứ đưa vào, còn MySQL thì không nhận ra biến lạ.

Sửa: `docker rm shop`, rồi chạy lại với `MYSQL_ROOT_PASSWORD`.

</details>

### 15.3. Khó: Nâng cấp mà không mất dữ liệu

Bạn có container `db` chạy MySQL, dữ liệu trong volume `shop-data`. Bạn muốn thêm giới hạn RAM 1 GB cho nó. Hãy làm sao cho dữ liệu còn nguyên, và giải thích vì sao an toàn.

<details>
<summary><b>Gợi ý</b></summary>

Cách dễ nhớ nhất là tạo container mới với tùy chọn mới. Dữ liệu nằm ở đâu? Xóa container có đụng tới chỗ đó không?

</details>

<details>
<summary><b>Lời giải</b></summary>

```console
$ docker stop db
db
$ docker rm db
db
$ docker volume ls
DRIVER    VOLUME NAME
local     shop-data
$ docker run -d --name db --memory 1g -e MYSQL_ROOT_PASSWORD=secret -v shop-data:/var/lib/mysql mysql:8.4
6917b1919f336e0b5b5d90241c7502b1d3a7e52720831414fe94d259b3a62f08
```

An toàn vì dữ liệu nằm trong volume `shop-data`, không nằm trong container. `docker rm` không đụng tới volume có tên, bằng chứng là `docker volume ls` vẫn thấy nó.

Đây là cách nghĩ quan trọng nhất của Docker: **container là thứ dùng xong thì bỏ và tạo lại được**. Muốn đổi cấu hình thì thay cái mới, không sửa cái cũ. Dữ liệu quan trọng phải để ở ngoài.

Nhớ dùng `docker stop` trước để MySQL kịp lưu xong dữ liệu. (Riêng giới hạn RAM còn đổi được bằng `docker update`, nhưng đa số tùy chọn khác như cổng thì phải tạo lại.)

</details>

---

## 16. Câu hỏi ôn tập

### Vòng đời và lệnh run

<details>
<summary><b>Câu 1:</b> <code>docker run</code> và <code>docker start</code> khác nhau thế nào?</summary>

`docker run` tạo một container mới từ image rồi chạy. `docker start` chạy lại một container đã dừng.

</details>

<details>
<summary><b>Câu 2:</b> <code>docker stop</code> và <code>docker rm</code> khác nhau thế nào?</summary>

`stop` chỉ dừng, dữ liệu trong container còn nguyên. `rm` xóa hẳn container cùng dữ liệu ghi bên trong.

</details>

<details>
<summary><b>Câu 3:</b> Thứ tự các phần trong lệnh <code>docker run</code> là gì?</summary>

Tùy chọn của Docker, rồi tên image, rồi lệnh chạy bên trong container.

</details>

<details>
<summary><b>Câu 4:</b> <code>-it</code> dùng khi nào?</summary>

Khi muốn gõ phím tương tác với chương trình bên trong, ví dụ mở `bash` hay `mysql`.

</details>

<details>
<summary><b>Câu 5:</b> <code>--rm</code> có tác dụng gì?</summary>

Container tự xóa ngay khi dừng, hợp với các lệnh chạy thử một lần.

</details>

<details>
<summary><b>Câu 6:</b> Lỗi <code>The container name is already in use</code> xử lý ra sao?</summary>

Tên đã có container khác giữ. Chạy lại cái cũ bằng `docker start`, hoặc `docker rm -f` rồi tạo mới.

</details>

### Quan sát và đi vào trong

<details>
<summary><b>Câu 7:</b> Lệnh nào xem log của container <code>web</code> và theo dõi liên tục?</summary>

`docker logs -f web`. Nhấn `Ctrl + C` để thoát, container vẫn chạy.

</details>

<details>
<summary><b>Câu 8:</b> Container đã dừng thì có xem được log không?</summary>

Có. `docker logs` vẫn đọc được, miễn là container chưa bị xóa.

</details>

<details>
<summary><b>Câu 9:</b> <code>docker exec</code> khác <code>docker run</code> ở điểm nào?</summary>

`exec` chạy thêm lệnh trong một container đang chạy, còn `run` tạo container mới từ image.

</details>

<details>
<summary><b>Câu 10:</b> Lệnh nào mở <code>bash</code> trong container <code>web</code>?</summary>

`docker exec -it web bash`. Image không có `bash` thì dùng `sh`.

</details>

<details>
<summary><b>Câu 11:</b> Gõ <code>exit</code> sau <code>docker exec -it web bash</code> thì container có dừng không?</summary>

Không. Chỉ `bash` kết thúc, tiến trình chính của container vẫn chạy.

</details>

<details>
<summary><b>Câu 12:</b> Chép file <code>a.txt</code> từ máy vào <code>/tmp</code> của container <code>web</code> bằng lệnh nào?</summary>

`docker cp a.txt web:/tmp/`. Đổi chỗ hai vế thì chép ngược ra ngoài: `docker cp web:/tmp/a.txt .`. Container đang dừng cũng chép được.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao không nên sửa file trực tiếp trong container để dùng lâu dài?</summary>

Xóa container là mất hết phần đã sửa. Thay đổi lâu dài phải đóng gói vào image.

</details>

### Cổng và biến môi trường

<details>
<summary><b>Câu 14:</b> Hai container nginx cùng nghe cổng 80 bên trong có bị xung đột không?</summary>

Không, vì mỗi container có mạng riêng. Chỉ cổng bên ngoài mới phải khác nhau.

</details>

<details>
<summary><b>Câu 15:</b> Lỗi <code>port is already allocated</code> nghĩa là gì?</summary>

Cổng trên máy bạn đã có chương trình hoặc container khác dùng. Đổi số bên trái của `-p`.

</details>

<details>
<summary><b>Câu 16:</b> <code>-p 127.0.0.1:3307:3306</code> khác <code>-p 3307:3306</code> ở điểm nào?</summary>

Cách đầu chỉ cho chính máy bạn truy cập. Cách sau mở cho mọi máy nối được tới máy bạn.

</details>

<details>
<summary><b>Câu 17:</b> Biến môi trường dùng để làm gì trong Docker?</summary>

Đưa cấu hình vào container lúc khởi động, như mật khẩu hay tên database, mà không phải sửa image.

</details>

<details>
<summary><b>Câu 18:</b> Làm sao biết một image nhận những biến môi trường nào?</summary>

Đọc trang giới thiệu của image đó trên Docker Hub. Ví dụ trang của `mysql` liệt kê `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`. Đặt một biến mà image không hiểu thì không có lỗi gì, chỉ là không có tác dụng.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao không nên coi biến môi trường là nơi giấu mật khẩu an toàn?</summary>

Ai chạy được `docker inspect` đều đọc được các biến đó. Thử gõ `docker inspect db` rồi tìm mục `Env` là thấy ngay. Với máy ở nhà thì chấp nhận được, trên máy chủ thật thì xem phần secrets ở [bài 8](./08-production-and-troubleshooting.md).

</details>

### Vì sao container tắt

<details>
<summary><b>Câu 20:</b> Container sống tới khi nào?</summary>

Tới khi tiến trình chính của nó kết thúc. Các tiến trình phụ mở bằng `docker exec` không tính. Vì vậy muốn container sống lâu thì tiến trình chính phải chạy mãi, như một máy chủ web.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao <code>docker run -d ubuntu</code> tắt ngay lập tức?</summary>

Tiến trình chính là `bash`, không có ai gõ phím nên nó hết việc và thoát với mã 0.

</details>

<details>
<summary><b>Câu 22:</b> Kể ba bước tìm nguyên nhân khi container vừa chạy đã tắt.</summary>

Xem `docker ps -a`, đọc mã thoát, rồi đọc `docker logs`. Mã 0 là chạy xong việc, mã 1 là lỗi của chương trình, 137 là bị ép tắt, 127 là không tìm thấy lệnh. Dòng cuối của log thường nói ra nguyên nhân.

</details>

<details>
<summary><b>Câu 23:</b> Mã thoát 137 thường do đâu?</summary>

Bị ép tắt: hết RAM, bị `docker kill`, hoặc `docker stop` chờ quá 10 giây.

</details>

<details>
<summary><b>Câu 24:</b> <code>docker stop</code> làm gì khi chương trình không chịu dừng?</summary>

Gửi yêu cầu dừng, chờ tối đa 10 giây theo mặc định, rồi ép tắt.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao với database nên dùng <code>docker stop</code> thay vì <code>docker kill</code>?</summary>

`stop` cho database thời gian lưu nốt dữ liệu rồi tự thoát, `kill` thì tắt ngang.

</details>

### Dữ liệu và dọn dẹp

<details>
<summary><b>Câu 26:</b> Vì sao xóa container MySQL rồi tạo lại thì mất dữ liệu?</summary>

Dữ liệu ghi trong container cũ. Container mới bắt đầu lại từ image, vốn không có dữ liệu của bạn.

</details>

<details>
<summary><b>Câu 27:</b> Volume là gì?</summary>

Là chỗ chứa dữ liệu do Docker quản lý, nằm ngoài container, nên xóa container không mất.

</details>

<details>
<summary><b>Câu 28:</b> Viết tùy chọn để MySQL cất dữ liệu trong volume <code>db-data</code>.</summary>

`-v db-data:/var/lib/mysql`. Phần sau dấu `:` phải đúng là thư mục MySQL cất dữ liệu. Gõ sai thì không có lỗi gì, chỉ là xóa container vẫn mất dữ liệu.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao đổi <code>MYSQL_ROOT_PASSWORD</code> mà mật khẩu vẫn như cũ?</summary>

MySQL chỉ đọc biến này ở lần khởi tạo đầu tiên. Volume cũ đã có sẵn mật khẩu.

</details>

<details>
<summary><b>Câu 30:</b> Lệnh nào xem Docker đang chiếm bao nhiêu ổ đĩa?</summary>

`docker system df`. Nó chia ra image, container, volume, cache build, và cho biết dọn được bao nhiêu. Dọn bằng `docker system prune`, đọc kỹ câu hỏi trước khi gõ `y`.

</details>

---

| [« Bài 1: Làm quen với Docker](./01-overview.md) | [Về đầu trang](#bài-2-làm-việc-với-container-containers) | [Bài 3: Image và Dockerfile »](./03-images-and-dockerfile.md) |
| :--- | :---: | ---: |
