# Bài 8: Vận hành ổn định và tìm lỗi (Production and Troubleshooting)

> **Docker · Bài 8**
>
> Chạy được trên máy mình là một chuyện. Chạy suốt đêm trên máy chủ mà không ai trông lại là chuyện khác: chương trình tự chết, RAM cạn, ổ đĩa đầy, có người dò mật khẩu. Bài này chuẩn bị cho bạn từng tình huống đó, và cho bạn một **quy trình tìm lỗi** dùng được với mọi container.

**Sau bài này bạn sẽ nắm được:**

- [x] Cho container tự sống lại, và biết khi nào nó **không** tự sống lại
- [x] Dừng container êm, không cắt ngang việc đang làm
- [x] Đặt trần RAM, CPU, và chỉnh bộ nhớ Java cho khớp
- [x] Chặn cảnh log làm đầy ổ đĩa
- [x] Khóa container lại theo danh sách kiểm tra bảo mật
- [x] Tìm lỗi theo quy trình, kể cả khi container chết liên tục

**Bản đồ bài học:**

```mermaid
mindmap
  root((Vận hành))
    Sống khỏe
      restart
      healthcheck
      Dừng êm
    Có giới hạn
      RAM và CPU
      Java heap
      Log
    An toàn
      Không root
      Chỉ đọc
      Secrets
      Quét lỗ hổng
    Tìm lỗi
      ps
      logs
      inspect
      exec
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mỗi mục đều có thí nghiệm **làm hỏng** một container. Hãy tự tay làm hỏng rồi quan sát.
> 2. Khi dạy, chia lớp làm hai đội: một đội phá container, đội kia tìm nguyên nhân chỉ bằng lệnh Docker.
> 3. In bảng ở mục 7 ra giấy. Người đi làm nhiều năm vẫn cần tới nó.

> [!NOTE]
> **Kiến thức cần có trước:** mã thoát và `docker logs` ([bài 2](./02-containers.md#7-vì-sao-container-tự-tắt)), Dockerfile ([bài 3](./03-images-and-dockerfile.md)), Compose ([bài 6](./06-docker-compose.md)).
>
> **Cách đọc khung lệnh:** dòng bắt đầu bằng `$` là lệnh bạn gõ (**không gõ dấu `$`**), các dòng còn lại là kết quả máy in ra. Dấu `...` là phần đã lược bớt.
>
> **Môi trường:** Docker Engine 29 trên Linux, máy thử có 8 GB RAM.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Tự sống lại](#1-tự-sống-lại)
2. [Dừng êm](#2-dừng-êm)
3. [Giới hạn RAM, CPU và Java](#3-giới-hạn-ram-cpu-và-java)
4. [Log không được làm đầy ổ đĩa](#4-log-không-được-làm-đầy-ổ-đĩa)
5. [Khóa container lại](#5-khóa-container-lại)
6. [File Compose cho máy chủ thật](#6-file-compose-cho-máy-chủ-thật)
7. [Quy trình tìm lỗi](#7-quy-trình-tìm-lỗi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An cho quán bán xuyên đêm, giao cho nhân viên rồi về ngủ. Sáng ra An thấy đủ chuyện: bếp tắt từ 2 giờ mà không ai bật lại, một khách ăn hết phần của cả quán, giấy in hóa đơn chất đầy lối đi, cửa kho thì quên khóa.

An không thể thức canh cả đêm. An viết **nội quy**:

- Bếp tắt thì tự bật lại.
- Mỗi bàn gọi tối đa bao nhiêu món.
- Hóa đơn cũ quá ba xấp thì bỏ đi.
- Ai làm việc nào thì chỉ có chìa khóa phòng đó.
- Có chuyện thì kiểm tra theo **đúng thứ tự** dán trên tường.

![Nội quy quán đêm: bếp tự bật lại, giới hạn món, bỏ hóa đơn cũ, chìa khóa riêng, danh sách kiểm tra khi có chuyện](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/08-story.png)

Bài này dịch từng dòng nội quy đó sang Docker.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Production** | Môi trường thật, có người dùng thật | Quán đang mở bán |
| **Healthcheck** | Câu hỏi định kỳ "còn phục vụ được không?" | Gõ cửa bếp hỏi thăm |
| **`SIGTERM`** | Lời **xin** chương trình dừng lại | "Hết giờ rồi, dọn dẹp rồi về nhé" |
| **`SIGKILL`** | Lệnh **ép** dừng ngay | Cúp cầu dao |
| **OOM** | Hết bộ nhớ (*out of memory*), hệ thống tắt chương trình | Quá tải, mời ra ngoài |
| **Java heap** | Phần RAM Java dùng để chứa các object | Mặt bàn bếp |
| **Secret** | Thông tin bí mật như mật khẩu, khóa | Chìa khóa két |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 4, 7 | Container tự sống lại, log không đầy ổ, biết quy trình tìm lỗi |
| **Lần hai** | 2, 3, 6 | Dừng êm, đặt giới hạn, có file Compose cho máy chủ thật |
| **Khi ôn phỏng vấn** | 5 | Trả lời câu hỏi về bảo mật container |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Tự sống lại

### 1.1. Chính sách khởi động lại

```console
$ docker run -d --name web --restart unless-stopped nginx
f73c3a774e9853a22c7625929dda2e546ba8f995e0a2b2c55ebe1ba32209e790
```

Giả lập nginx bị tắt giữa chừng, từ **bên trong**:

```console
$ docker exec web nginx -s stop
2026/12/23 11:06:32 [notice] 22#22: signal process started
```

```console
$ docker ps --format "table {{.Names}}\t{{.Status}}"
NAMES     STATUS
web       Up 1 second
$ docker inspect -f "so lan khoi dong lai: {{.RestartCount}}" web
so lan khoi dong lai: 1
```

Docker tự bật lại. Bốn lựa chọn đã gặp ở [bài 2](./02-containers.md#10-giới-hạn-tài-nguyên-và-tự-khởi-động-lại):

| Chính sách | Chương trình tự chết | Bạn gõ `docker stop` | Máy khởi động lại |
| :--- | :--- | :--- | :--- |
| `no` (mặc định) | Nằm im | Nằm im | Nằm im |
| `on-failure` | Bật lại nếu có lỗi (mã khác 0) | Nằm im | Nằm im |
| `unless-stopped` | Bật lại | Nằm im | Bật lại, trừ khi bạn đã dừng nó |
| `always` | Bật lại | Nằm im, nhưng **bật lại** khi Docker khởi động | Bật lại |

Máy chủ thường dùng `unless-stopped`.

### 1.2. Sống mà như chết

Chương trình **chưa chết** nhưng không phục vụ được nữa, ví dụ bị treo, thì chính sách trên không giúp gì. Thử một nginx có healthcheck, rồi xóa trang chủ của nó:

```console
$ docker run -d --name web --restart unless-stopped \
  --health-cmd "curl -f http://localhost/ || exit 1" --health-interval 2s --health-retries 2 nginx
244203bb508ac78bdae72ea13a7af495b6aad1bfb30e343060144017893d9d5b
```

```console
$ docker exec web rm /usr/share/nginx/html/index.html
```

```console
$ docker ps --format "table {{.Names}}\t{{.Status}}"
NAMES     STATUS
web       Up 9 seconds (unhealthy)
$ docker inspect -f "so lan khoi dong lai: {{.RestartCount}}" web
so lan khoi dong lai: 0
```

> [!IMPORTANT]
> Docker đánh dấu `unhealthy` nhưng **không tự khởi động lại**. Healthcheck chỉ là **báo cáo**. Compose dùng nó để chờ đúng thứ tự, còn việc thay container bị bệnh là của công cụ điều phối như Swarm, Kubernetes.

Vậy healthcheck có ích gì? `docker ps` nhìn một cái là biết ai đang bệnh, và hệ thống cảnh báo có thể dựa vào đó.

![Tiến trình chết thì Docker bật lại, còn treo thì chỉ bị đánh dấu unhealthy chứ không bật lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/08-restart-health.png)

### 1.3. Healthcheck tốt là thế nào?

- **Hỏi đúng việc chính:** gọi vào `/health`, không phải chỉ xem tiến trình còn sống.
- **Nhẹ:** vài giây chạy một lần, đừng bắt nó làm việc nặng.
- **Có thời gian khởi động:** ứng dụng Java cần chục giây mới lên. Thêm `start_period: 30s` để trong khoảng đó chưa bị tính là lỗi.

---

## 2. Dừng êm

### 2.1. Xin trước, ép sau

`docker stop` gửi `SIGTERM` (xin dừng), chờ 10 giây, rồi mới gửi `SIGKILL` (ép dừng). Trong 10 giây đó chương trình tốt sẽ trả lời nốt khách đang chờ, đóng kết nối database, rồi mới thoát.

Nhưng lời xin đó chỉ gửi tới **tiến trình số 1**. Nếu số 1 là một cái vỏ `bash` không chuyển lời thì sao?

```console
$ docker run -d --name good nginx nginx -g "daemon off;"
90155e26fba257896198370ac24c2d39b5b228680579bede6d9e7d9ad3f520d7
$ docker run -d --name bad nginx bash -c "nginx -g 'daemon off;'; echo xong"
adcd6ec540f9a9da4193189651739aa2c518ba80dfeff68d18da2222edbe5126
```

```console
$ time docker stop good
good

real	0m0.118s
user	0m0.019s
sys	0m0.006s
$ time docker stop bad
bad

real	0m10.169s
user	0m0.020s
sys	0m0.008s
$ docker ps -a --format "table {{.Names}}\t{{.Status}}"
NAMES     STATUS
bad       Exited (137) Less than a second ago
good      Exited (0) 10 seconds ago
```

![Lời xin dừng tới thẳng chương trình thì dừng êm, bị vỏ bash chặn lại thì sau 10 giây bị ép tắt](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/08-graceful-stop.png)

`good` dừng gần như ngay lập tức. `bad` không nghe thấy gì, chờ đủ 10 giây rồi bị ép tắt, mã **137**. Mỗi lần cập nhật, khách đang dùng dở sẽ bị cắt ngang.

### 2.2. Cách làm đúng

- Viết `CMD` dạng ngoặc vuông: `CMD ["java", "-jar", "app.jar"]`.
- Bắt buộc phải có file `start.sh` thì dòng cuối viết `exec java -jar app.jar`. Chữ `exec` làm Java **thay chỗ** của vỏ `bash`, trở thành số 1.
- Việc dở dang cần lâu hơn 10 giây thì tăng thời gian chờ: `stop_grace_period: 30s` trong Compose.
- Spring Boot: từ bản 3.4 đã tự phục vụ nốt các yêu cầu đang xử lý rồi mới tắt. Bản cũ hơn thì thêm `server.shutdown=graceful`.

---

## 3. Giới hạn RAM, CPU và Java

### 3.1. Java nhìn thấy bao nhiêu RAM?

Java tự chọn kích thước heap tối đa theo RAM nó **nhìn thấy**, mặc định khoảng **một phần tư**. Xem thử với ba cách chạy:

```console
$ docker run --rm eclipse-temurin:21-jre java -XX:+PrintFlagsFinal -version 2>/dev/null | grep " MaxHeapSize"
   size_t MaxHeapSize                              = 2103443456                                {product} {ergonomic}
$ docker run --rm --memory 512m eclipse-temurin:21-jre java -XX:+PrintFlagsFinal -version 2>/dev/null | grep " MaxHeapSize"
   size_t MaxHeapSize                              = 134217728                                 {product} {ergonomic}
$ docker run --rm --memory 512m eclipse-temurin:21-jre java -XX:MaxRAMPercentage=70 -XX:+PrintFlagsFinal -version 2>/dev/null | grep " MaxHeapSize"
   size_t MaxHeapSize                              = 377487360                                 {product} {ergonomic}
```

Con số tính bằng byte. Đổi ra:

| Cách chạy | Heap tối đa |
| :--- | :--- |
| Không giới hạn, máy 8 GB | Khoảng 2 GB |
| `--memory 512m` | Khoảng **128 MB** |
| `--memory 512m` và `MaxRAMPercentage=70` | Khoảng 360 MB |

Dòng giữa là cái bẫy: cho container 512 MB mà Java chỉ dám dùng 128 MB làm heap, nên có thể báo `OutOfMemoryError` dù container còn dư RAM. Ngược lại, đừng đặt 100%: ngoài heap, Java còn cần RAM cho nhiều thứ khác, vượt trần là bị hệ thống tắt.

![Container 512 MB: mặc định heap chỉ 128 MB, đặt 70 phần trăm thì heap 360 MB và vẫn chừa chỗ cho phần còn lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/08-java-heap.png)

Trong Dockerfile hoặc Compose:

```yaml
environment:
  JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=70"
```

### 3.2. Hai kiểu hết bộ nhớ

| Dấu hiệu | Ai hết? | Hướng xử lý |
| :--- | :--- | :--- |
| Log có `java.lang.OutOfMemoryError`, container có thể vẫn sống | **Heap** đầy | Tăng heap, hoặc tìm chỗ code giữ object quá nhiều |
| Container biến mất, mã 137, `OOMKilled=true`, log **không có gì** | **Container** vượt trần | Tăng `--memory`, hoặc giảm phần trăm heap |

---

## 4. Log không được làm đầy ổ đĩa

Mặc định, Docker lưu mọi dòng log vào một file và **không bao giờ xóa bớt**. Một ứng dụng nói nhiều có thể ăn hết ổ đĩa sau vài tuần.

Đặt trần cho từng container:

```console
$ docker run -d --name chatty --log-opt max-size=1m --log-opt max-file=3 ubuntu:24.04 \
  bash -c "yes 'mot dong log rat dai de lam day o dia' | head -c 20000000; sleep 100"
0b9f369281c8078a253624499e5b97d02300083b239fa86567e90dfdae19c408
```

Container này in ra 20 MB chữ. Xem trên ổ đĩa chỉ còn bao nhiêu (đường dẫn này chỉ xem được trên Linux):

```console
$ sudo sh -c 'ls -sh /var/lib/docker/containers/*/*-json.log*' | awk '{print $1}'
764K
980K
980K
$ docker rm -f chatty
chatty
```

Chỉ giữ ba file, mỗi file tối đa 1 MB. Dòng cũ nhất bị bỏ đi.

Muốn áp dụng cho **mọi** container tạo mới, sửa file `/etc/docker/daemon.json` (trên Docker Desktop: **Settings**, mục **Docker Engine**) rồi khởi động lại Docker:

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```

> Container đã tạo từ trước **vẫn giữ cài đặt cũ**, phải tạo lại mới có tác dụng.

**Quy tắc cho ứng dụng:** hãy in log ra màn hình (`System.out`, hoặc cấu hình mặc định của Spring Boot), **đừng ghi vào file** trong container. In ra màn hình thì `docker logs` đọc được và Docker quản lý giúp.

---

## 5. Khóa container lại

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Danh sách kiểm tra

| # | Việc | Vì sao | Cách làm |
| :---: | :--- | :--- | :--- |
| 1 | Không chạy bằng `root` | Bị chiếm quyền cũng không có quyền cao nhất | `USER app` trong Dockerfile |
| 2 | Ổ đĩa chỉ đọc | Kẻ xấu không cài thêm được gì | `read_only: true` |
| 3 | Bỏ các quyền đặc biệt của Linux | Ứng dụng web không cần tới | `cap_drop: [ALL]` |
| 4 | Không cho leo quyền | Chặn đường từ tài khoản thường lên `root` | `no-new-privileges:true` |
| 5 | Chỉ mở cổng cần thiết | Ít cửa thì ít trộm | Bỏ `ports` của database |
| 6 | Không để mật khẩu trong image | Ai có image cũng đọc được | `.env` hoặc secrets |
| 7 | Image nhỏ, cập nhật thường xuyên | Ít phần thừa, ít lỗ hổng | Multi-stage, build lại định kỳ |
| 8 | Không dùng `--privileged` | Gần như trao cả máy cho container | Tìm cách khác |

Thử mục 2:

```console
$ docker run --rm --read-only ubuntu:24.04 touch /hack.sh
touch: cannot touch '/hack.sh': Read-only file system
$ docker run --rm --read-only --tmpfs /tmp ubuntu:24.04 bash -c "touch /tmp/a && echo ghi duoc vao /tmp"
ghi duoc vao /tmp
```

`--tmpfs /tmp` cho một chỗ ghi tạm nằm trong RAM. Nhiều ứng dụng (có Java) cần thư mục `/tmp` để làm việc.

### 5.2. Hai thứ tuyệt đối tránh

> [!CAUTION]
> **Đừng gắn `/var/run/docker.sock` vào container** nếu không hiểu rõ. File này là đường gọi thẳng tới Docker daemon. Ai có nó thì tạo được container mới gắn **cả ổ đĩa của máy**, tức là làm chủ máy. Nhiều hướng dẫn trên mạng bảo bạn gắn vào mà không cảnh báo.

> [!CAUTION]
> **Đừng chạy image lạ.** Ưu tiên image có nhãn **Docker Official Image** hoặc **Verified Publisher** trên Docker Hub.

### 5.3. Secrets: kín hơn biến môi trường

Biến môi trường hiện nguyên hình trong `docker inspect`. Compose có **secrets**: mật khẩu nằm trong một file, được gắn vào `/run/secrets/` của đúng những service cần. Image `mysql` hỗ trợ sẵn, chỉ cần thêm đuôi `_FILE`:

```yaml
services:
  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    file: ./db_password.txt        # không đưa file này lên Git
```

```console
$ docker compose up -d
Container sec-db-1 Running
$ docker inspect -f "{{range .Config.Env}}{{println .}}{{end}}" sec-db-1 | grep MYSQL_ROOT
MYSQL_ROOT_PASSWORD_FILE=/run/secrets/db_password
$ docker compose exec db ls /run/secrets
db_password
```

`docker inspect` chỉ thấy **đường dẫn**, không thấy mật khẩu. Với Spring Boot, thêm `spring.config.import=optional:configtree:/run/secrets/` là đọc được các file này như thuộc tính bình thường.

### 5.4. Quét lỗ hổng

Image chứa rất nhiều phần mềm của người khác, và lỗ hổng được phát hiện mỗi ngày. Docker có công cụ `docker scout`:

```bash
docker scout quickview menu-app:3.0
docker scout cves menu-app:3.0
```

Kết quả liệt kê lỗ hổng theo mức độ và gợi ý image nền mới hơn. Cách sửa thường rất đơn giản: **build lại với bản mới của image nền**.

```bash
docker build --pull -t menu-app:3.1 .
```

`--pull` buộc Docker lấy bản mới nhất của image nền thay vì dùng bản cũ đang có trên máy.

---

## 6. File Compose cho máy chủ thật

Áp dụng tất cả vào dự án ở [bài 7](./07-full-stack-project.md). Tạo thêm file `compose.prod.yaml` chỉ chứa phần **thêm vào**, để file gốc vẫn gọn:

```yaml
x-common: &common                       # khối dùng chung, đặt tên là "common"
  restart: unless-stopped
  security_opt:
    - no-new-privileges:true
  logging:
    driver: json-file
    options:
      max-size: "10m"
      max-file: "3"

services:
  web:
    <<: *common                         # dán khối dùng chung vào đây
    mem_limit: 128m

  api:
    <<: *common
    mem_limit: 512m
    cpus: 1.0
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    environment:
      JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=70"

  db:
    <<: *common
    mem_limit: 1g
    stop_grace_period: 1m               # cho MySQL đủ giờ lưu dữ liệu
```

`&common` và `<<: *common` là cách YAML dùng lại một đoạn, khỏi chép ba lần. Chạy với **cả hai** file, file sau bổ sung cho file trước:

```console
$ docker compose -f compose.yaml -f compose.prod.yaml up -d
Volume pho-app_db-data Created
Network pho-app_front Created
Network pho-app_back Created
Container pho-app-db-1 Healthy
Container pho-app-api-1 Healthy
Container pho-app-web-1 Started
```

```console
$ docker compose exec api whoami
app
$ docker compose exec api touch /app/hack
touch: cannot touch '/app/hack': Read-only file system
$ docker stats --no-stream --format "table {{.Name}}\t{{.MemUsage}}"
NAME            MEM USAGE / LIMIT
pho-app-web-1   3.352MiB / 128MiB
pho-app-api-1   37.07MiB / 512MiB
pho-app-db-1    439.6MiB / 1GiB
```

Ứng dụng chạy bằng tài khoản thường, ổ đĩa chỉ đọc, mỗi container có trần riêng.

---

## 7. Quy trình tìm lỗi

### 7.1. Năm bước

```mermaid
flowchart TD
    A["1. docker ps -a<br/>nó sống hay chết?"] --> B{"Trạng thái?"}
    B -- "Exited / Restarting" --> C["2. docker logs<br/>nó nói gì trước khi chết?"]
    B -- "Up" --> D["2. docker logs -f<br/>vừa thao tác vừa xem"]
    C --> E["3. docker inspect<br/>mã thoát, OOMKilled, biến môi trường, volume"]
    D --> F["4. docker exec<br/>vào trong, thử từng tầng"]
    E --> G["5. Chạy lại với bash<br/>để tự tay thử"]
    F --> G
```

| Thấy | Nghi ngờ đầu tiên |
| :--- | :--- |
| `Exited (0)` | Hết việc. Tiến trình chính không phải loại chạy mãi |
| `Exited (1)` | Lỗi của chương trình. Đọc log |
| `Exited (125)` | Chính lệnh `docker run` sai |
| `Exited (126)` | Có file nhưng không chạy được, thường thiếu quyền chạy |
| `Exited (127)` | Không tìm thấy lệnh |
| `Exited (137)` | Hết RAM, hoặc bị ép tắt |
| `Restarting` | Chết rồi bật lại liên tục |
| `Up (unhealthy)` | Sống nhưng không phục vụ được |

### 7.2. Container chết liên tục thì vào bằng cách nào?

Nó chết quá nhanh nên `docker exec` không kịp. Dựng thử một ca như vậy:

```bash
#!/bin/bash
echo "Dang doc cau hinh..."
cat /app/config/app.conf || exit 1
exec sleep infinity
```
```dockerfile
FROM ubuntu:24.04
WORKDIR /app
COPY start.sh .
RUN chmod +x start.sh
CMD ["./start.sh"]
```

```console
$ docker build -t crashy .
...
$ docker run -d --name crashy --restart unless-stopped crashy
6d80dcc275e4fff97dc1356aa1a96bc026702fd35a663639cbb36c4e7021a5be
```

```console
$ docker ps --format "table {{.Names}}\t{{.Status}}"
NAMES           STATUS
crashy          Restarting (1) 1 second ago
pho-app-web-1   Up 11 seconds
pho-app-api-1   Up 15 seconds (healthy)
pho-app-db-1    Up 24 seconds (healthy)
$ docker logs --tail 2 crashy
Dang doc cau hinh...
cat: /app/config/app.conf: No such file or directory
$ docker exec crashy ls
Error response from daemon: Container 6d80dcc275e4fff97dc1356aa1a96bc026702fd35a663639cbb36c4e7021a5be is restarting, wait until the container is running
```

Cách vào: tạo container **mới** từ cùng image, nhưng **thay lệnh khởi động** bằng `bash`:

```bash
docker run -it --rm crashy bash
```

```text
root@12b572520bbd:/app# ls /app
start.sh
root@12b572520bbd:/app# ls /app/config
ls: cannot access '/app/config': No such file or directory
root@12b572520bbd:/app# exit
exit
```

(Image dùng `ENTRYPOINT` thì viết `docker run -it --rm --entrypoint bash crashy`.) Thấy ngay thư mục `config` không có trong image. Nguyên nhân: quên `COPY`, hoặc quên gắn `-v` lúc chạy.

### 7.3. Vài lệnh cứu nguy khác

| Muốn biết | Lệnh |
| :--- | :--- |
| Vừa có chuyện gì xảy ra với các container | `docker events --since 10m` |
| Container này sửa những file nào | `docker diff api` |
| Bên trong đang chạy những gì | `docker top api` |
| Cấu hình **thật sự** đang dùng | `docker compose config` |
| Lấy file ra kể cả khi container đã dừng | `docker cp api:/app/x.log .` |
| Java đang kẹt ở đâu | `docker kill --signal=QUIT api` rồi xem `docker logs` |

```console
$ docker top pho-app-api-1 -o pid,args
PID                 COMMAND
25853               java -cp .:/usr/share/java/mariadb-java-client.jar App
$ docker events --since 1m --until 0s --filter type=container --filter container=crashy --format '{{.Action}} {{index .Actor.Attributes "exitCode"}}'
create
start
die 1
start
die 1
...
```

`docker events` cho thấy nhịp chết rồi sống lại của `crashy`: `create`, `start`, `die 1`, rồi lặp lại.

### 7.4. Ổ đĩa đầy

Dấu hiệu: `no space left on device`. Kiểm tra theo thứ tự hay gặp:

```bash
docker system df                  # cái gì chiếm nhiều nhất?
docker builder prune              # xóa cache build, thường lấy lại nhiều nhất
docker image prune -a             # xóa image không dùng
```

Nếu vẫn đầy, xem log của container (mục 4) và các volume mồ côi (`docker volume ls`). Đọc kỹ trước khi xóa volume.

---

## 8. Đoán kết quả

### 8.1. Có tự sống lại không?

Container chạy với `--restart unless-stopped`. Trong ba trường hợp, trường hợp nào nó tự bật lại?

1. Chương trình bên trong bị lỗi và thoát với mã 1.
2. Bạn gõ `docker stop`.
3. Healthcheck chuyển sang `unhealthy`.

<details>
<summary><b>Xem đáp án</b></summary>

Chỉ trường hợp **1**. Trường hợp 2 là bạn chủ động dừng. Trường hợp 3 Docker chỉ đánh dấu, không làm gì thêm.

</details>

### 8.2. Hết RAM kiểu nào?

Container Java chạy với `--memory 512m`. Sau vài giờ nó biến mất. `docker logs` không có lỗi gì, `docker inspect` cho `OOMKilled=true`. Bạn tăng `MaxRAMPercentage` từ 70 lên 95. Đúng hay sai?

<details>
<summary><b>Xem đáp án</b></summary>

Sai, còn làm nặng thêm. Container bị tắt vì **tổng** RAM vượt 512 MB, không phải vì heap đầy. Cho heap lớn hơn thì càng mau vượt trần. Nên tăng `--memory`, hoặc **giảm** phần trăm heap.

</details>

### 8.3. Chỉ đọc

```bash
docker run --rm --read-only -v data:/data ubuntu:24.04 bash -c "touch /data/a; touch /b"
```

<details>
<summary><b>Xem đáp án</b></summary>

```console
$ docker run --rm --read-only -v data:/data ubuntu:24.04 bash -c "touch /data/a; touch /b"
touch: cannot touch '/b': Read-only file system
$ docker volume rm data
data
```

`/data/a` tạo được, `/b` thì không. `--read-only` khóa lớp ghi của container, còn volume là chỗ riêng, vẫn ghi được. Nhờ vậy ứng dụng vừa bị khóa vừa lưu được dữ liệu ở đúng chỗ cho phép.

</details>

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Không đặt `restart` trên máy chủ | Máy khởi động lại là mọi thứ nằm im |
| 2 | Tưởng `unhealthy` sẽ tự khởi động lại | Docker chỉ báo cáo. Cần theo dõi, hoặc công cụ điều phối |
| 3 | Khởi động bằng file `.sh` mà quên `exec` | Dừng chậm 10 giây và cắt ngang việc đang làm |
| 4 | Không giới hạn RAM | Một container lỗi kéo sập cả máy |
| 5 | Đặt `--memory` mà quên chỉnh Java | Heap chỉ bằng một phần tư trần |
| 6 | Không giới hạn log | Vài tuần sau ổ đĩa đầy |
| 7 | Ghi log vào file trong container | `docker logs` trống trơn, xóa container là mất |
| 8 | Gắn `docker.sock` vào container lạ | Trao quyền làm chủ cả máy |
| 9 | Dùng `--privileged` cho xong chuyện | Mất gần hết lớp bảo vệ. Tìm đúng quyền còn thiếu |
| 10 | Thấy lỗi là xóa container chạy lại | Mất log, mất manh mối. Lưu log trước: `docker logs api > api.log` |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - `restart: unless-stopped` lo chuyện chương trình **chết**. Healthcheck chỉ **báo cáo** chuyện treo.
> - `docker stop` xin trước, 10 giây sau mới ép. Chương trình phải là **tiến trình số 1** mới nghe được.
> - Luôn đặt trần RAM. Java mặc định chỉ lấy một phần tư làm heap, chỉnh bằng `MaxRAMPercentage`.
> - Log mặc định không giới hạn. Đặt `max-size` và `max-file`.
> - Bảo mật: không `root`, chỉ đọc, bỏ quyền thừa, ít cổng, không gắn `docker.sock`, cập nhật image nền.
> - Tìm lỗi: `ps -a`, `logs`, `inspect`, `exec`, rồi chạy lại image với `bash`.

**Trả lời phỏng vấn trong 30 giây:** *"Khi đưa container lên production, em đặt restart unless-stopped, healthcheck, giới hạn RAM và CPU, và xoay vòng log. Em chạy bằng tài khoản thường, ổ đĩa chỉ đọc, bỏ các capability không cần, và không để mật khẩu trong image. Ứng dụng Java em chỉnh MaxRAMPercentage theo giới hạn của container. Khi có lỗi, em xem trạng thái và mã thoát, đọc log, inspect, rồi chạy image với bash để tái hiện."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** mỗi bài là một ca "cấp cứu". Ghi ra giấy bạn đã kiểm tra những gì, theo thứ tự nào.

### 11.1. Dễ: Đọc bệnh án

Với mỗi dòng của `docker ps -a`, hãy nói điều đầu tiên bạn nghi ngờ và lệnh tiếp theo bạn sẽ gõ:

```text
NAMES   STATUS
a       Exited (127) 2 minutes ago
b       Exited (137) 5 minutes ago
c       Restarting (1) 3 seconds ago
d       Up 2 hours (unhealthy)
```

<details>
<summary><b>Gợi ý</b></summary>

Tra bảng ở mục 7.1.

</details>

<details>
<summary><b>Lời giải</b></summary>

| Container | Nghi ngờ | Lệnh tiếp theo |
| :---: | :--- | :--- |
| `a` | Sai tên lệnh trong `CMD` | `docker inspect -f "{{.Config.Cmd}}" a` |
| `b` | Hết RAM | `docker inspect -f "{{.State.OOMKilled}}" b` |
| `c` | Lỗi lúc khởi động, lặp lại mãi | `docker logs --tail 20 c` |
| `d` | Chương trình treo, hoặc lệnh healthcheck sai | `docker inspect -f "{{json .State.Health.Log}}" d` |

</details>

### 11.2. Vừa: Container đa nghi

Chạy một container nginx: tự khởi động lại, tối đa 100 MB RAM, log tối đa 5 MB và 2 file, ổ đĩa chỉ đọc. Nó sẽ **không chạy được** ngay. Tìm nguyên nhân bằng log và sửa.

<details>
<summary><b>Gợi ý</b></summary>

nginx cần ghi vào vài thư mục lúc chạy. Log sẽ nói tên thư mục. Cho nó chỗ ghi tạm bằng `--tmpfs`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```console
$ docker run -d --name n1 --read-only nginx
d2c376fc44be739cd34884455b95916b1367c8bd58da40b0e07ad7ac83402638
```

```console
$ docker logs n1 2>&1 | grep emerg
2026/12/23 11:08:13 [emerg] 1#1: mkdir() "/var/lib/nginx/body" failed (30: Read-only file system)
$ docker rm -f n1
n1
```

nginx cần ghi vào thư mục đệm và `/run`. Cho nó các chỗ ghi tạm:

```console
$ docker run -d --name n1 --restart unless-stopped --memory 100m \
  --log-opt max-size=5m --log-opt max-file=2 \
  --read-only --tmpfs /var/cache/nginx --tmpfs /run --tmpfs /var/lib/nginx --tmpfs /tmp nginx
c62ff511e1f370f4d4d49642de6776c03baf63a51214ee6213d76c0a7d0abccf
```

```console
$ docker ps --format "table {{.Names}}\t{{.Status}}"
NAMES     STATUS
n1        Up 2 seconds
$ docker rm -f n1
n1
```

Tên thư mục đệm có thể khác nhau tùy cách đóng gói nginx (`/var/cache/nginx` hoặc `/var/lib/nginx`), hãy tin vào log trên máy bạn. Cách làm thì luôn giống nhau: bật chỉ đọc, xem nó kêu thiếu chỗ nào, mở đúng chỗ đó.

</details>

### 11.3. Khó: Dừng êm với script

Dựng image có `start.sh` in `Bat dau`, rồi chạy nginx. Yêu cầu: `docker stop` phải xong **dưới 1 giây**. Đo trước và sau khi sửa.

<details>
<summary><b>Gợi ý</b></summary>

Xem lại mục 2.2. Chỉ cần thêm **một chữ** vào dòng cuối của `start.sh`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```bash
#!/bin/bash
echo "Bat dau"
exec nginx -g "daemon off;"      # bản cũ không có chữ exec
```

```dockerfile
FROM nginx
COPY start.sh /start.sh
RUN chmod +x /start.sh
ENTRYPOINT []
CMD ["/start.sh"]
```

`s1` chạy bản không có `exec`, `s2` chạy bản có `exec`:

```console
$ time docker stop s1
s1

real	0m10.153s
user	0m0.018s
sys	0m0.009s
$ time docker stop s2
s2

real	0m0.132s
user	0m0.020s
sys	0m0.004s
```

Không có `exec`, `bash` là số 1 và giữ lời xin dừng cho riêng mình. Có `exec`, nginx thay chỗ `bash` nên nghe được trực tiếp.

</details>

---

## 12. Câu hỏi ôn tập

### Sống khỏe

<details>
<summary><b>Câu 1:</b> <code>restart: unless-stopped</code> nghĩa là gì?</summary>

Tự bật lại khi chương trình thoát hoặc khi máy khởi động lại, trừ khi chính bạn đã dừng nó.

</details>

<details>
<summary><b>Câu 2:</b> Container <code>unhealthy</code> có tự khởi động lại không?</summary>

Không. Docker chỉ đánh dấu. Compose dùng trạng thái này để chờ đúng thứ tự.

</details>

<details>
<summary><b>Câu 3:</b> Healthcheck tốt nên kiểm tra điều gì?</summary>

Việc chính của ứng dụng, ví dụ gọi `/health`, và phải nhẹ vì chạy liên tục.

</details>

<details>
<summary><b>Câu 4:</b> <code>start_period</code> trong healthcheck để làm gì?</summary>

Cho ứng dụng thời gian khởi động, trong khoảng đó kiểm tra thất bại chưa bị tính.

</details>

<details>
<summary><b>Câu 5:</b> <code>on-failure</code> khác <code>unless-stopped</code> thế nào?</summary>

`on-failure` chỉ bật lại khi mã thoát khác 0. `unless-stopped` bật lại cả khi thoát bình thường.

</details>

### Dừng êm

<details>
<summary><b>Câu 6:</b> <code>docker stop</code> gửi tín hiệu gì trước, gì sau?</summary>

Gửi `SIGTERM` để xin dừng, chờ 10 giây theo mặc định, rồi gửi `SIGKILL` để ép dừng.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao có container mất đúng 10 giây mới dừng?</summary>

Tiến trình số 1 không xử lý hoặc không chuyển `SIGTERM`, nên phải chờ hết giờ rồi bị ép.

</details>

<details>
<summary><b>Câu 8:</b> Chữ <code>exec</code> ở dòng cuối của <code>start.sh</code> có tác dụng gì?</summary>

Chương trình thay chỗ của vỏ `bash`, trở thành tiến trình số 1 và nhận được tín hiệu dừng.

</details>

<details>
<summary><b>Câu 9:</b> <code>stop_grace_period</code> trong Compose dùng khi nào?</summary>

Khi chương trình cần hơn 10 giây để làm nốt việc, như database lớn.

</details>

### Tài nguyên và log

<details>
<summary><b>Câu 10:</b> Mặc định Java lấy bao nhiêu RAM làm heap tối đa?</summary>

Khoảng một phần tư RAM nó nhìn thấy, tức là theo giới hạn của container nếu có.

</details>

<details>
<summary><b>Câu 11:</b> Chỉnh phần trăm RAM dành cho heap bằng tùy chọn nào?</summary>

`-XX:MaxRAMPercentage`, ví dụ 70. Trong container thường đặt qua biến môi trường `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=70`, không phải sửa Dockerfile. Phần còn lại dành cho stack của các luồng, metaspace và chính máy ảo.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao không đặt heap bằng 100% giới hạn của container?</summary>

Java còn cần RAM ngoài heap. Tổng vượt trần thì container bị hệ thống tắt.

</details>

<details>
<summary><b>Câu 13:</b> Phân biệt <code>OutOfMemoryError</code> trong log và <code>OOMKilled=true</code>.</summary>

Cái đầu là heap của Java đầy. Cái sau là cả container vượt giới hạn RAM và bị hệ thống tắt.

</details>

<details>
<summary><b>Câu 14:</b> Mặc định Docker có giới hạn dung lượng log không?</summary>

Không. Với `json-file` phải tự đặt `max-size` và `max-file`.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao ứng dụng trong container nên in log ra màn hình thay vì ghi file?</summary>

Để `docker logs` đọc được, Docker quản lý được, và không mất khi xóa container.

</details>

<details>
<summary><b>Câu 16:</b> Sửa <code>daemon.json</code> rồi khởi động lại Docker, container cũ có theo cài đặt log mới không?</summary>

Không. Phải tạo lại container. Cấu hình log được ghi vào container ngay lúc tạo. Với Compose thì `docker compose up -d --force-recreate`.

</details>

### Bảo mật

<details>
<summary><b>Câu 17:</b> Kể bốn việc để khóa container chặt hơn.</summary>

Không chạy bằng `root`, ổ đĩa chỉ đọc, bỏ các capability, đặt `no-new-privileges`.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao gắn <code>docker.sock</code> vào container là nguy hiểm?</summary>

Ai có nó thì điều khiển được Docker daemon, tạo được container gắn cả ổ đĩa của máy.

</details>

<details>
<summary><b>Câu 19:</b> Bật <code>--read-only</code> mà ứng dụng cần ghi file tạm thì làm sao?</summary>

Thêm `--tmpfs /tmp` để có chỗ ghi tạm trong RAM. Trong Compose viết `tmpfs: ["/tmp"]`. Tomcat của Spring Boot cũng cần chỗ này để chạy.

</details>

<details>
<summary><b>Câu 20:</b> <code>--read-only</code> có chặn ghi vào volume không?</summary>

Không. Nó chỉ khóa lớp ghi của container. Vì vậy database vẫn ghi được vào volume của nó, còn kẻ xâm nhập thì không thả được file lạ vào chỗ khác.

</details>

<details>
<summary><b>Câu 21:</b> Secrets của Compose hơn biến môi trường ở điểm nào?</summary>

Mật khẩu nằm trong file ở `/run/secrets`, không hiện ra trong `docker inspect`.

</details>

<details>
<summary><b>Câu 22:</b> <code>docker build --pull</code> để làm gì?</summary>

Lấy bản mới nhất của image nền, nhờ đó có các bản vá bảo mật.

</details>

### Tìm lỗi

<details>
<summary><b>Câu 23:</b> Kể năm bước tìm lỗi một container.</summary>

`docker ps -a`, `docker logs`, `docker inspect`, `docker exec`, rồi chạy lại image với `bash`.

</details>

<details>
<summary><b>Câu 24:</b> Container chết liên tục, <code>docker exec</code> không kịp, vào xem bằng cách nào?</summary>

Tạo container mới từ cùng image nhưng thay lệnh khởi động bằng `bash`.

</details>

<details>
<summary><b>Câu 25:</b> Image dùng <code>ENTRYPOINT</code> thì mở <code>bash</code> thế nào?</summary>

`docker run -it --rm --entrypoint bash TÊN_IMAGE`. Tùy chọn `--entrypoint` phải đứng trước tên image. Image nhỏ không có `bash` thì thử `sh`.

</details>

<details>
<summary><b>Câu 26:</b> Mã thoát 126 và 127 khác nhau thế nào?</summary>

126 là tìm thấy file nhưng không chạy được, thường do thiếu quyền. 127 là không tìm thấy lệnh.

</details>

<details>
<summary><b>Câu 27:</b> Lệnh nào cho xem các sự kiện vừa xảy ra với container?</summary>

`docker events --since 10m`. Tìm các dòng `die`, `oom`, `kill`, `restart`. Rất hữu ích khi container tự biến mất mà log không nói gì.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao không nên vội xóa container bị lỗi?</summary>

Xóa là mất log và manh mối. Hãy lưu log lại trước. Ghi ra file bằng `docker logs web > web.log 2>&1`, rồi xem `docker inspect` để biết mã thoát và `OOMKilled`.

</details>

<details>
<summary><b>Câu 29:</b> Gặp <code>no space left on device</code> thì xem gì trước?</summary>

`docker system df` để biết cái gì chiếm chỗ. Cache build và log thường là thủ phạm.

</details>

<details>
<summary><b>Câu 30:</b> Lệnh nào cho biết cấu hình Compose thật sự sau khi ghép file và biến môi trường?</summary>

`docker compose config`. Dùng khi không hiểu vì sao một giá trị trong `.env` không có tác dụng. Cẩn thận khi gửi cho người khác, vì nó in ra cả mật khẩu.

</details>

---

| [« Bài 7: Dự án hoàn chỉnh](./07-full-stack-project.md) | [Về đầu trang](#bài-8-vận-hành-ổn-định-và-tìm-lỗi-production-and-troubleshooting) | [Bài 9: Triển khai và CI/CD »](./09-deployment-and-ci-cd.md) |
| :--- | :---: | ---: |
