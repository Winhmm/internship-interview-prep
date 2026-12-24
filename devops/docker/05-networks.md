# Bài 5: Mạng giữa các container (Networking)

> **Docker · Bài 5**
>
> "Ứng dụng chạy ngoài thì được, bỏ vào container thì không nối được MySQL." Đây là câu hỏi về Docker được hỏi nhiều nhất trên mạng, và nguyên nhân gần như luôn là chữ `localhost`. Học xong bài này bạn sẽ không bao giờ kẹt ở đó nữa.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích vì sao `localhost` trong container không phải là máy bạn
- [x] Tạo một mạng riêng để các container gọi nhau **bằng tên**
- [x] Biết khi nào cần `-p`, khi nào không
- [x] Giấu database khỏi bên ngoài bằng cách tách mạng
- [x] Tìm lỗi mạng theo từng bước, không đoán mò

**Bản đồ bài học:**

```mermaid
mindmap
  root((Mạng))
    localhost là ai
      Trong container
      Trên máy bạn
    Mạng tự tạo
      Gọi bằng tên
      Không cần -p
    Cổng
      Cổng trong
      Cổng ngoài
    Bảo vệ
      Tách mạng
      Giấu database
    Tìm lỗi
      Cùng mạng chưa
      Đúng tên chưa
      Đúng cổng chưa
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Với mỗi lệnh `curl` trong bài, hãy tự hỏi: "lệnh này đang đứng **ở đâu** mà gọi?" Trên máy bạn, hay trong container nào?
> 2. Khi dạy, cho mỗi học sinh đóng vai một container, viết tên lên giấy. Hai bạn "cùng phòng" mới được gọi tên nhau.
> 3. Chép bảng 4 câu hỏi ở mục 8 ra giấy, dán cạnh màn hình.

> [!NOTE]
> **Kiến thức cần có trước:** dùng được `-p`, `docker exec` ([bài 2](./02-containers.md)) và gắn được file cấu hình bằng `-v` ([bài 4](./04-volumes.md)).
>
> **Cách đọc khung lệnh:** dòng bắt đầu bằng `$` là lệnh bạn gõ (**không gõ dấu `$`**), các dòng còn lại là kết quả máy in ra. Dấu `...` là phần đã lược bớt.
>
> **Môi trường:** Docker Engine 29. Lệnh `curl` dùng để "vào một trang web bằng dòng lệnh". Windows 10 trở lên có sẵn, trong PowerShell hãy gõ `curl.exe`.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [localhost là ai?](#1-localhost-là-ai)
2. [Gọi nhau bằng tên](#2-gọi-nhau-bằng-tên)
3. [Cổng trong và cổng ngoài](#3-cổng-trong-và-cổng-ngoài)
4. [Gọi ra máy bạn](#4-gọi-ra-máy-bạn)
5. [Tách mạng để giấu database](#5-tách-mạng-để-giấu-database)
6. [Bên dưới có gì?](#6-bên-dưới-có-gì)
7. [Các loại mạng khác](#7-các-loại-mạng-khác)
8. [Tìm lỗi mạng theo từng bước](#8-tìm-lỗi-mạng-theo-từng-bước)
9. [Ví dụ tổng hợp: lễ tân chia khách](#9-ví-dụ-tổng-hợp-lễ-tân-chia-khách)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An thuê một tòa nhà để mở quán. Tầng dưới là **quầy thu ngân**, tầng trên là **nhà bếp**, mỗi nơi một phòng riêng, có điện thoại nội bộ.

Hôm đầu tiên, thu ngân cần gọi món. Bạn ấy nhấc máy và nói: "Cho gặp **ở đây**." Tổng đài nối bạn ấy với... chính bạn ấy.

Hôm sau An cho hai phòng vào chung một tổng đài và dán tên lên từng máy. Giờ thu ngân chỉ cần nói "cho gặp **bếp**". Khách ngoài đường thì chỉ gọi được số của quầy thu ngân, không ai gọi thẳng vào bếp được.

![Nói gặp ở đây thì tự gọi cho mình, còn cùng tổng đài thì gọi bếp là tới bếp, khách ngoài đường chỉ gọi được quầy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/05-story.png)

"Ở đây" chính là **`localhost`**. Tổng đài là **mạng Docker**. Tên dán trên máy là **tên container**. Số cho khách ngoài đường là cổng mở bằng **`-p`**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`localhost`** | "Chính tôi". Ai nói thì là người đó | Chữ "ở đây" |
| **Địa chỉ IP** | Dãy số chỉ một máy trong mạng, ví dụ `172.18.0.2` | Số điện thoại |
| **Mạng Docker (network)** | Nhóm các container nói chuyện được với nhau | Tổng đài nội bộ |
| **DNS** | Dịch vụ đổi tên thành địa chỉ IP | Danh bạ điện thoại |
| **Bridge** | Loại mạng mặc định, dùng trong một máy | Tổng đài của một tòa nhà |
| **Reverse proxy** | Người đứng cửa, nhận khách rồi chuyển vào trong | Lễ tân |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Cho hai container nói chuyện được với nhau |
| **Lần hai** | 4, 5, 8, 9 | Gọi ra máy bạn, giấu database, tự tìm lỗi |
| **Khi ôn phỏng vấn** | 6, 7 | Hiểu chuyện bên dưới và các loại mạng khác |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. localhost là ai?

### 1.1. Thử cho thấy

Chạy một nginx mở cổng 8080. Từ **máy bạn** gọi `localhost:8080` thì được. Còn từ **một container khác** thì sao?

```console
$ docker run -d --name web -p 8080:80 nginx
a050d7b871cfbb64f6eeabb11ad4e63195b9a52a4f26d0adf41481013ce18c50
```

```console
$ curl -s localhost:8080 | grep title
<title>Welcome to nginx!</title>
$ docker run --rm nginx curl -sS localhost:8080
curl: (7) Failed to connect to localhost port 8080 after 0 ms: Couldn't connect to server
```

Cùng một địa chỉ, một bên được, một bên *Failed to connect*. Vì `localhost` luôn có nghĩa là **"chính tôi"**, mà mỗi container là một "tôi" riêng.

![Trên máy bạn localhost là máy bạn, trong container localhost là chính container đó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/05-localhost.png)

> [!IMPORTANT]
> Trong container, `localhost` là **chính container đó**. Không phải máy bạn, cũng không phải container khác.

Vì vậy ứng dụng trong container mà cấu hình `jdbc:mysql://localhost:3306` thì nó đang đi tìm MySQL **trong chính mình**, và dĩ nhiên không thấy.

### 1.2. Vậy phải gọi bằng gì?

| Ứng dụng đang chạy ở | MySQL đang chạy ở | Gọi bằng |
| :--- | :--- | :--- |
| Máy bạn (chạy từ IntelliJ) | Container, có `-p 3306:3306` | `localhost:3306` |
| Container | Container khác | **Tên container**, ví dụ `db:3306` (mục 2) |
| Container | Cài thẳng trên máy bạn | `host.docker.internal:3306` (mục 4) |

Ba dòng này giải quyết gần hết các câu hỏi về mạng.

---

## 2. Gọi nhau bằng tên

### 2.1. Mạng mặc định không có danh bạ

Không nói gì thì mọi container vào chung một mạng tên `bridge`. Trong mạng này, gọi bằng tên **không được**:

```console
$ docker run --rm nginx curl -sS http://web
curl: (6) Could not resolve host: web
```

*Could not resolve host*: không tra ra tên `web`. Mạng mặc định giống tổng đài mà không có danh bạ.

### 2.2. Tự tạo mạng

```console
$ docker network create pho-net
0ba9376af30159d9de225f6e6036c792eb032077c61a9672af4331f293caae77
$ docker network connect pho-net web
$ docker run --rm --network pho-net nginx curl -s http://web | grep title
<title>Welcome to nginx!</title>
```

- `docker network create`: lập một tổng đài mới.
- `docker network connect`: cho container **đang chạy** tham gia.
- `--network pho-net`: container mới vào thẳng mạng này.

Giờ gọi `http://web` là tới. Trong mạng tự tạo, Docker có sẵn **DNS**: tên container là tên gọi, Docker tự đổi ra địa chỉ IP.

![Hai container cùng mạng pho-net, gọi tên web thì Docker tra danh bạ ra địa chỉ IP](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/05-dns.png)

> **Quy tắc nhớ:** cứ có từ hai container trở lên cần nói chuyện với nhau thì **tự tạo một mạng**.

### 2.3. Vì sao không dùng địa chỉ IP?

```console
$ docker inspect -f "{{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}" web
172.17.0.2 172.18.0.2
```

`web` có hai địa chỉ vì đang ở hai mạng. Gọi bằng IP vẫn được, nhưng xóa container rồi tạo lại thì IP có thể đổi. Tên thì không đổi.

---

## 3. Cổng trong và cổng ngoài

### 3.1. Container gọi nhau không cần -p

Tạo một container **không mở cổng nào** ra ngoài:

```console
$ docker run -d --name kitchen --network pho-net nginx
5999e0571ed1c01ca080dfdc85c0e1c970850526cc3c6ae4539a7a25a5304674
```

```console
$ docker run --rm --network pho-net nginx curl -s http://kitchen | grep title
<title>Welcome to nginx!</title>
$ docker port kitchen
```

Vẫn gọi được, dù `docker port` trống trơn. `-p` chỉ dành cho người **bên ngoài** gọi vào. Cùng mạng thì mọi cổng đều thông.

### 3.2. Lỗi dùng nhầm cổng ngoài

`web` chạy với `-p 8080:80`. Từ container khác gọi `web:8080` hay `web:80`?

```console
$ docker run --rm --network pho-net nginx curl -sS http://web:8080
curl: (7) Failed to connect to web port 8080 after 1 ms: Couldn't connect to server
$ docker run --rm --network pho-net nginx curl -s http://web:80 | grep title
<title>Welcome to nginx!</title>
```

Phải dùng **cổng trong**: `80`. Số 8080 chỉ có ý nghĩa trên máy bạn.

![Từ ngoài gọi cổng 8080, còn container cùng mạng gọi thẳng cổng 80](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/05-ports.png)

| Đứng ở đâu mà gọi | Địa chỉ đúng |
| :--- | :--- |
| Trình duyệt trên máy bạn | `localhost:8080` |
| Container cùng mạng | `web:80` |

### 3.3. Nối vào MySQL

Đây là tình huống bạn sẽ gặp mỗi ngày. MySQL chạy trong mạng `pho-net`, **không** mở cổng:

```console
$ docker run -d --name db --network pho-net -e MYSQL_ROOT_PASSWORD=secret mysql:8.4
e0abdbafaa0efdb89a84db397dac4fc4bad7d38f9481cd3e5f27ae39cc34d3a3
```

Chờ khởi động xong, dùng một container khác làm máy khách, gọi bằng tên `db`:

```console
$ docker run --rm --network pho-net mysql:8.4 mysql -h db -uroot -psecret -e "SELECT 'ket noi thanh cong' AS result;"
result
ket noi thanh cong
```

`-h db` là "máy chủ tên `db`". Với ứng dụng Java, chuỗi kết nối sẽ là `jdbc:mysql://db:3306/...`.

---

## 4. Gọi ra máy bạn

Đôi khi MySQL cài thẳng trên máy bạn, còn ứng dụng thì ở trong container. Docker Desktop có sẵn một cái tên đặc biệt: **`host.docker.internal`**, nghĩa là "cái máy đang chứa tôi".

Trên **Linux**, phải tự khai báo tên này bằng `--add-host`:

Ví dụ trên máy đang có một trang web nhỏ ở cổng 9000:

```console
$ docker run --rm --add-host host.docker.internal:host-gateway nginx curl -s http://host.docker.internal:9000
toi la may cua ban
```

> **Vẫn không nối được MySQL trên máy?** Có thể MySQL chỉ cho kết nối từ chính máy đó (`bind-address = 127.0.0.1`), hoặc tài khoản chỉ được phép đăng nhập từ `localhost`. Cách nhẹ nhàng hơn là chạy luôn MySQL bằng Docker.

---

## 5. Tách mạng để giấu database

Càng ít người gọi được tới database càng tốt. Một hệ thống gọn gàng thường có hai mạng:

- **front**: cổng vào và ứng dụng.
- **back**: ứng dụng và database.

```console
$ docker network create front
80ad69263688080fde1daa21c997eb3e73fe1dd79e2471fc58c5915d9bb61353
$ docker network create --internal back
6798d0669e95598357102ce0a116bbade3089b8d3f07e7e92aa7b3a451c0d1d2
$ docker run -d --name gateway --network front -p 8080:80 nginx
6d7a66b9c31e6c2c2339b60f27084f12b8fca604810539c4c9ea918dc3e41569
$ docker run -d --name app --network front nginx
5bd9bc48ed5766e366a29214b69dc835f71667ab93a8fc4de4c04041a65a44e5
$ docker network connect back app
$ docker run -d --name store --network back nginx
1290e7c0dddf4e1940e58f1c365c5684e6daf25d72eebfc4ad839e04ec050a23
```

(Ở đây mượn nginx đóng cả ba vai cho nhanh.) Thử xem ai gọi được ai:

```console
$ docker exec app curl -s http://store | grep title
<title>Welcome to nginx!</title>
$ docker exec gateway curl -sS http://store
curl: (6) Could not resolve host: store
```

![Mạng front có cổng vào và ứng dụng, mạng back có ứng dụng và database, chỉ ứng dụng đứng ở cả hai mạng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/05-two-networks.png)

`app` đứng ở **cả hai** mạng nên gọi được. `gateway` chỉ ở `front`, thậm chí **không tra ra tên** `store`. Lỡ `gateway` bị chiếm quyền thì kẻ xấu vẫn chưa chạm được vào dữ liệu.

`--internal` làm mạng `back` không đi ra Internet được, thêm một lớp bảo vệ.

> [!CAUTION]
> Cách giấu database đơn giản nhất: **đừng viết `-p`** cho nó. Cần dùng Workbench thì viết `-p 127.0.0.1:3307:3306` để chỉ máy bạn vào được. Rất nhiều database bị đánh cắp vì mở cổng 3306 cho cả Internet.

---

## 6. Bên dưới có gì?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Mỗi container có một "card mạng" ảo riêng, nối bằng một sợi dây ảo vào một "bộ chia" ảo gọi là **bridge**. Mỗi mạng bạn tạo là một bộ chia riêng, có một dải địa chỉ riêng:

```console
$ docker network create demo
261a8971489222900a83d44597deccab8c414b042515eeaed949c0afa9196d2d
$ docker network inspect -f "{{range .IPAM.Config}}{{.Subnet}} {{.Gateway}}{{end}}" demo
172.18.0.0/16 172.18.0.1
$ docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
45a9bbe18949   bridge    bridge    local
261a89714892   demo      bridge    local
21255910a261   host      host      local
69ae44d5f05f   none      null      local
```

`Subnet` là dải địa chỉ, `Gateway` là cửa ra. Khi container gọi ra Internet, gói tin đi qua cửa này rồi mượn địa chỉ của máy bạn. Khi bạn dùng `-p`, Docker thêm một quy tắc chuyển tiếp: ai gõ cổng 8080 của máy thì đưa vào cổng 80 của container.

---

## 7. Các loại mạng khác

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Loại | Nghĩa | Dùng khi |
| :--- | :--- | :--- |
| `bridge` | Mạng riêng trong một máy | Gần như luôn luôn |
| `host` | Dùng thẳng mạng của máy, không ngăn cách | Cần tốc độ mạng tối đa trên Linux. `-p` không có tác dụng |
| `none` | Không có mạng | Chạy việc không cần mạng, muốn thật an toàn |
| `overlay` | Nối container ở **nhiều máy** | Dùng với Docker Swarm |

```console
$ docker run --rm --network none nginx curl -sS http://example.com
curl: (6) Could not resolve host: example.com
```

---

## 8. Tìm lỗi mạng theo từng bước

Đừng đoán. Trả lời lần lượt **bốn câu hỏi**, dừng ở câu đầu tiên trả lời "không":

```mermaid
flowchart TD
    A{"1. Bên kia có<br/>đang chạy không?"} -- "Không" --> A1["docker ps -a<br/>docker logs"]
    A -- "Có" --> B{"2. Hai bên có<br/>cùng mạng không?"}
    B -- "Không" --> B1["docker network connect"]
    B -- "Có" --> C{"3. Đúng tên chưa?<br/>Không phải localhost?"}
    C -- "Chưa" --> C1["Dùng tên container"]
    C -- "Rồi" --> D{"4. Đúng cổng<br/>TRONG chưa?"}
    D -- "Chưa" --> D1["Dùng số bên phải của -p"]
    D -- "Rồi" --> E["Chương trình bên kia chưa sẵn sàng,<br/>hoặc chỉ nghe ở 127.0.0.1"]
```

Thông báo lỗi cũng cho biết đang kẹt ở câu nào:

| Thông báo | Nghĩa là | Kẹt ở câu |
| :--- | :--- | :---: |
| `Could not resolve host`, `UnknownHostException` | Không tra ra tên | 2 hoặc 3 |
| `Connection refused`, `Failed to connect` | Tới nơi rồi, nhưng không ai nghe ở cổng đó | 1 hoặc 4 |
| Chờ mãi rồi `timed out` | Bị tường lửa chặn, hoặc không có đường tới | 2 |

**Lệnh hay dùng** (đứng trong container bị lỗi mà thử):

```bash
docker network inspect pho-net                 # ai đang ở trong mạng này?
docker exec app getent hosts db                # tên db ra địa chỉ nào?
docker exec app curl -sS http://web:80         # gọi thử
```

**Bẫy cuối cùng:** chương trình của bạn chỉ nghe ở `127.0.0.1` **bên trong** container. Khi đó `-p` cũng vô ích, vì cửa mở mà bên trong chỉ chịu tiếp chính mình. Trong container, chương trình phải nghe ở `0.0.0.0` (mọi địa chỉ). Spring Boot và nginx mặc định đã làm đúng. Một số công cụ như Vite hay Flask thì phải chỉnh.

---

## 9. Ví dụ tổng hợp: lễ tân chia khách

Dựng một hệ thống giống ngoài đời: khách chỉ gặp **lễ tân** (nginx làm reverse proxy). Lễ tân xem đường dẫn rồi chuyển vào đúng quầy bên trong: `/pho` tới quầy phở, `/tra` tới quầy trà.

![Khách vào cổng 8080 gặp lễ tân, lễ tân chuyển /pho tới quầy phở và /tra tới quầy trà, hai quầy không mở cổng ra ngoài](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/05-reverse-proxy.png)

**Bước 1:** file `gateway.conf` cho lễ tân.

```nginx
server {
    listen 80;
    location /pho { proxy_pass http://pho-stall/; }
    location /tra { proxy_pass http://tea-stall/; }
}
```

`pho-stall` và `tea-stall` chính là **tên container**. Không có địa chỉ IP nào trong file.

**Bước 2:** hai quầy, không mở cổng.

```console
$ docker network create quan-an
cca5f973f5a56aefab30690d671b28f42e7fee8f380d87c8c176d0afc4885ffe
$ docker run -d --name pho-stall --network quan-an -v "$(pwd)/pho:/usr/share/nginx/html:ro" nginx
e6af2d802b71865065a1377400d24a350f6f24f6679f40243c9635ee132d932f
$ docker run -d --name tea-stall --network quan-an -v "$(pwd)/tea:/usr/share/nginx/html:ro" nginx
18e259e04fb48bd315dcc11b415e88baaf5f2122c4cb0a921dd8d83d1d8bb962
```

(Thư mục `pho` và `tea` mỗi nơi có một file `index.html` ghi một dòng giới thiệu quầy.)

**Bước 3:** lễ tân, nơi duy nhất mở cổng.

```console
$ docker run -d --name gateway --network quan-an -p 8080:80 -v "$(pwd)/gateway.conf:/etc/nginx/conf.d/default.conf:ro" nginx
444775b475faff20449104a95941ae895ed9b66b5beacd43dc2ed5f6db986a6c
```

```console
$ curl -s localhost:8080/pho
Quay pho: pho bo 45000
$ curl -s localhost:8080/tra
Quay tra: tra da 3000
```

Một cổng duy nhất, hai dịch vụ phía sau. Thêm quầy thứ ba chỉ cần thêm một container và một dòng cấu hình.

**Dọn dẹp**, đúng thứ tự: container trước, mạng sau.

```console
$ docker rm -f gateway pho-stall tea-stall
gateway
pho-stall
tea-stall
$ docker network rm quan-an
quan-an
```

Bạn có thấy mệt không? Ba lệnh dài, một mạng, phải nhớ thứ tự, gõ sai một chữ là hỏng. Bài sau sẽ gom tất cả vào **một file** và chạy bằng **một lệnh**: Docker Compose.

---

## 10. Đoán kết quả

### 10.1. Có gọi được không?

```bash
docker network create a
docker network create b
docker run -d --name x --network a nginx
docker run -d --name y --network b nginx
docker exec x curl http://y
```

<details>
<summary><b>Xem đáp án</b></summary>

Không: *Could not resolve host: y*. Hai container ở hai mạng khác nhau, không tra ra tên của nhau. Chạy `docker network connect a y` thì gọi được.

</details>

### 10.2. Cổng nào?

```bash
docker network create net1
docker run -d --name db --network net1 -p 3307:3306 -e MYSQL_ROOT_PASSWORD=secret mysql:8.4
```

Ứng dụng Java trong container cùng mạng `net1` phải dùng chuỗi nào: `localhost:3307`, `db:3307` hay `db:3306`?

<details>
<summary><b>Xem đáp án</b></summary>

`db:3306`. Dùng tên container và cổng trong. `localhost:3307` chỉ đúng khi ứng dụng chạy thẳng trên máy bạn.

</details>

### 10.3. Hai container trùng cổng

Hai container nginx cùng mạng, cùng nghe cổng 80. Có đụng nhau không?

<details>
<summary><b>Xem đáp án</b></summary>

Không. Mỗi container có địa chỉ IP riêng, nên `web1:80` và `web2:80` là hai nơi khác nhau. Chỉ đụng khi hai bên cùng đòi một cổng **ngoài** bằng `-p`.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | Ứng dụng trong container gọi `localhost:3306` | `localhost` là chính nó. Dùng tên container |
| 2 | `Could not resolve host` / `UnknownHostException: db` | Khác mạng, hoặc đang ở mạng mặc định. Tự tạo mạng |
| 3 | Gọi container khác bằng cổng ngoài | Dùng cổng **trong** |
| 4 | Mở `-p 3306:3306` trên máy chủ | Cả Internet gõ cửa được. Bỏ `-p`, hoặc thêm `127.0.0.1:` |
| 5 | Viết cứng địa chỉ IP `172.18.0.3` | Tạo lại container là IP có thể đổi. Dùng tên |
| 6 | `host.docker.internal` không chạy trên Linux | Thêm `--add-host host.docker.internal:host-gateway` |
| 7 | Chương trình chỉ nghe `127.0.0.1` trong container | Cho nó nghe `0.0.0.0` |
| 8 | `Connection refused` ngay lúc vừa khởi động | MySQL chưa sẵn sàng. Chờ, hoặc cho ứng dụng thử lại |
| 9 | `docker network rm` báo *has active endpoints* | Còn container trong mạng. Xóa container trước |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - Trong container, **`localhost` là chính nó**.
> - Tự tạo mạng, cho các container vào chung, rồi **gọi nhau bằng tên**. Mạng mặc định không gọi tên được.
> - Cùng mạng thì dùng **cổng trong**, không cần `-p`. `-p` chỉ để bên ngoài gọi vào.
> - Gọi ra máy bạn bằng `host.docker.internal`.
> - Database **không** mở cổng ra ngoài. Tách mạng `front` và `back` để thêm an toàn.
> - Tìm lỗi bằng bốn câu hỏi: đang chạy chưa, cùng mạng chưa, đúng tên chưa, đúng cổng trong chưa.

| Muốn | Lệnh |
| :--- | :--- |
| Tạo mạng | `docker network create pho-net` |
| Chạy container trong mạng | `docker run --network pho-net ...` |
| Cho container đang chạy vào mạng | `docker network connect pho-net web` |
| Xem các mạng | `docker network ls` |
| Xem ai trong mạng | `docker network inspect pho-net` |
| Xóa mạng | `docker network rm pho-net` |

**Trả lời phỏng vấn trong 30 giây:** *"Mỗi container có mạng riêng, nên localhost trong container là chính nó. Để các container nói chuyện, em tạo một bridge network riêng và cho chúng gọi nhau bằng tên, vì Docker có sẵn DNS trong mạng tự tạo. Trong mạng dùng cổng của container, không cần publish. Chỉ dịch vụ cần cho người ngoài mới mở bằng -p, còn database thì để trong mạng nội bộ."*

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự gõ trước, bí quá 10 phút thì mở gợi ý. Xong mỗi bài nhớ xóa container trước, mạng sau.

### 13.1. Dễ: Hai người bạn

Tạo mạng `friends`, chạy hai container nginx tên `an` và `binh` trong đó, **không mở cổng**. Từ trong `an`, lấy tiêu đề trang web của `binh`.

<details>
<summary><b>Gợi ý</b></summary>

Dùng `docker exec` để đứng trong `an`, rồi `curl` tới `http://binh`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```console
$ docker network create friends
06074b3448eaa081ccba5da34d737bbba8b2756409befc0eb9b1ea5ce4b41c3d
$ docker run -d --name an --network friends nginx
bed921637454884cb1a7d0b4cb61174c33c4a58b8b0f44b6be5291730689b9b5
$ docker run -d --name binh --network friends nginx
f40ddbe7b11c05842009bcf1d5f1ae8e109f55a8e14812277588121f9fec5fa9
```

```console
$ docker exec an curl -s http://binh | grep title
<title>Welcome to nginx!</title>
$ docker rm -f an binh
an
binh
$ docker network rm friends
friends
```

</details>

### 13.2. Vừa: Bắt bệnh

Bạn của bạn chạy hai lệnh dưới đây rồi than "MySQL không nối được". Tìm lỗi bằng bốn câu hỏi ở mục 8, và sửa **mà không tạo lại** container nào.

```bash
docker run -d --name db -e MYSQL_ROOT_PASSWORD=secret mysql:8.4
docker run -d --name app nginx     # giả sử đây là ứng dụng, đang gọi tới db:3306
```

<details>
<summary><b>Gợi ý</b></summary>

Câu 1: cả hai đang chạy. Câu 2: chúng đang ở mạng nào? Mạng đó có danh bạ không?

</details>

<details>
<summary><b>Lời giải</b></summary>

```console
$ docker exec app curl -sS http://db:3306
curl: (6) Could not resolve host: db
$ docker network create shop-net
04ea9d0265bebcfe49567c45d7d626d1edd056aafb37a370d694a94297ca0ba1
$ docker network connect shop-net db
$ docker network connect shop-net app
$ docker exec app getent hosts db
172.18.0.2      db
```

Cả hai ở mạng `bridge` mặc định, nơi không gọi tên được. Cho cả hai vào một mạng tự tạo là xong, `getent hosts db` đã ra địa chỉ.

</details>

### 13.3. Khó: Chia tải cho hai đầu bếp

Dựng `gateway` (nginx) đứng trước **hai** container giống nhau `cook1` và `cook2`. Mỗi lần khách vào `localhost:8080`, lễ tân chuyển lần lượt cho từng đầu bếp. Chỉ `gateway` được mở cổng.

<details>
<summary><b>Gợi ý</b></summary>

nginx có khối `upstream` để gom nhiều máy chủ vào một tên, mặc định nó chia lần lượt. Muốn biết ai trả lời, cho mỗi đầu bếp một trang chủ khác nhau.

</details>

<details>
<summary><b>Lời giải</b></summary>

```nginx
upstream cooks {
    server cook1;
    server cook2;
}
server {
    listen 80;
    location / { proxy_pass http://cooks; }
}
```
```console
$ docker network create kitchen
fbd3baee8762dafae658bb7b1867a3a2f7ce29eb8a465dec854bfd4f46b93f1f
$ docker run -d --name cook1 --network kitchen nginx bash -c "echo 'dau bep 1' > /usr/share/nginx/html/index.html; nginx -g 'daemon off;'"
edcd72f128710b79734303bf02e3c1873f8044b53c750e30f80c17a63bb40e2f
$ docker run -d --name cook2 --network kitchen nginx bash -c "echo 'dau bep 2' > /usr/share/nginx/html/index.html; nginx -g 'daemon off;'"
97a776a16f2194d59749fd7cf3d2667cc63c757a0eae24da14ec4e17121c49a1
$ docker run -d --name gateway --network kitchen -p 8080:80 -v "$(pwd)/balance.conf:/etc/nginx/conf.d/default.conf:ro" nginx
96d2b5fd7b450b22e0787611665d7909422fe0563c023f40de50bfc4b489919a
```

```console
$ for i in 1 2 3 4; do curl -s localhost:8080; done
dau bep 1
dau bep 1
dau bep 2
dau bep 1
$ docker rm -f gateway cook1 cook2
gateway
cook1
cook2
$ docker network rm kitchen
kitchen
```

Hai đầu bếp có thể nhận khách không đều tuyệt đối, vì nginx chạy nhiều tiến trình và mỗi tiến trình chia lượt riêng. Đây chính là **cân bằng tải** (load balancing): đông khách thì thêm đầu bếp, khách không cần biết.

</details>

---

## 14. Câu hỏi ôn tập

### localhost và tên gọi

<details>
<summary><b>Câu 1:</b> Trong container, <code>localhost</code> là máy nào?</summary>

Là chính container đó, không phải máy bạn, cũng không phải container khác.

</details>

<details>
<summary><b>Câu 2:</b> Ứng dụng trong container cấu hình <code>localhost:3306</code> để tới MySQL ở container khác, vì sao lỗi?</summary>

Nó đi tìm MySQL trong chính mình. Phải dùng tên container của MySQL.

</details>

<details>
<summary><b>Câu 3:</b> Hai container cần gì để gọi nhau bằng tên?</summary>

Cùng nằm trong một mạng do bạn tự tạo. Tên ở đây là tên container, hoặc tên service nếu dùng Compose. Mạng mặc định thì không có tính năng này.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao ở mạng <code>bridge</code> mặc định không gọi tên được?</summary>

Mạng mặc định không có dịch vụ đổi tên thành địa chỉ (DNS) cho container.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao nên gọi bằng tên thay vì địa chỉ IP?</summary>

Tạo lại container thì IP có thể đổi, còn tên thì giữ nguyên.

</details>

<details>
<summary><b>Câu 6:</b> Ứng dụng chạy từ IntelliJ trên máy bạn, MySQL trong container có <code>-p 3307:3306</code>. Gọi địa chỉ nào?</summary>

`localhost:3307`, vì ứng dụng đang đứng trên máy bạn. Số 3307 là cổng ngoài. Tên container chỉ có nghĩa với các container khác, máy bạn không hiểu tên đó.

</details>

<details>
<summary><b>Câu 7:</b> Container gọi ra chương trình chạy trên máy bạn bằng tên gì?</summary>

`host.docker.internal`. Trên Linux phải thêm `--add-host host.docker.internal:host-gateway`.

</details>

### Mạng và cổng

<details>
<summary><b>Câu 8:</b> Lệnh nào tạo một mạng tên <code>pho-net</code>?</summary>

`docker network create pho-net`. Rồi cho container vào bằng `--network pho-net` lúc `docker run`. Xem các mạng đang có bằng `docker network ls`.

</details>

<details>
<summary><b>Câu 9:</b> Cho container đang chạy vào thêm một mạng bằng lệnh nào?</summary>

`docker network connect TÊN-MẠNG TÊN-CONTAINER`. Ví dụ `docker network connect pho-net web`, không cần khởi động lại. Rút ra thì dùng `disconnect`.

</details>

<details>
<summary><b>Câu 10:</b> Hai container cùng mạng gọi nhau có cần <code>-p</code> không?</summary>

Không. `-p` chỉ để bên ngoài gọi vào. Vì vậy database chỉ phục vụ ứng dụng trong mạng thì bỏ hẳn `-p` đi, vừa gọn vừa an toàn.

</details>

<details>
<summary><b>Câu 11:</b> Container chạy với <code>-p 8080:80</code>. Container cùng mạng gọi cổng nào?</summary>

Cổng 80, là cổng trong. Cổng 8080 chỉ có trên máy bạn. Nhầm hai số này là lỗi hay gặp nhất khi đưa ứng dụng vào Docker.

</details>

<details>
<summary><b>Câu 12:</b> Hai container cùng nghe cổng 80 trong một mạng có đụng nhau không?</summary>

Không, vì mỗi container có địa chỉ IP riêng. Giống hai nhà khác số cùng có một cửa chính. Chỉ khi cùng đưa ra một cổng **của máy bạn** thì mới đụng.

</details>

<details>
<summary><b>Câu 13:</b> Một container có thể ở nhiều mạng cùng lúc không?</summary>

Có. Nhờ vậy ứng dụng có thể đứng giữa mạng ngoài và mạng của database.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao <code>docker network rm</code> báo còn *active endpoints*?</summary>

Còn container trong mạng. Phải xóa hoặc ngắt container trước.

</details>

### An toàn

<details>
<summary><b>Câu 15:</b> Vì sao không nên mở <code>-p 3306:3306</code> trên máy chủ?</summary>

Mọi máy tới được máy chủ đều thử đăng nhập được vào database.

</details>

<details>
<summary><b>Câu 16:</b> Muốn chỉ máy mình nối được vào database trong container thì viết <code>-p</code> thế nào?</summary>

`-p 127.0.0.1:3307:3306`. Các máy khác trong mạng wifi sẽ không nối được. Bỏ phần `127.0.0.1` thì ai cùng mạng cũng thử được.

</details>

<details>
<summary><b>Câu 17:</b> Tách mạng <code>front</code> và <code>back</code> để làm gì?</summary>

Để cổng vào không gọi thẳng được tới database. Chỉ ứng dụng đứng ở cả hai mạng.

</details>

<details>
<summary><b>Câu 18:</b> <code>--internal</code> khi tạo mạng có tác dụng gì?</summary>

Container trong mạng đó không đi ra bên ngoài được. Hợp cho mạng chứa database: dù bị chiếm quyền, nó cũng không gửi dữ liệu ra ngoài được.

</details>

### Tìm lỗi

<details>
<summary><b>Câu 19:</b> Kể bốn câu hỏi khi tìm lỗi mạng.</summary>

Bên kia có đang chạy không, có cùng mạng không, đúng tên chưa, đúng cổng trong chưa.

</details>

<details>
<summary><b>Câu 20:</b> <code>Could not resolve host</code> thường do đâu?</summary>

Không tra ra tên: khác mạng, sai tên, hoặc đang ở mạng mặc định.

</details>

<details>
<summary><b>Câu 21:</b> <code>Connection refused</code> nói lên điều gì?</summary>

Đã tới được nơi, nhưng không có chương trình nào nghe ở cổng đó, hoặc nó chưa sẵn sàng.

</details>

<details>
<summary><b>Câu 22:</b> Lệnh nào cho biết những container nào đang ở trong một mạng?</summary>

`docker network inspect TÊN-MẠNG`. Tìm phần `Containers` trong kết quả, có cả tên và địa chỉ IP. Thiếu một bên là đã thấy nguyên nhân.

</details>

<details>
<summary><b>Câu 23:</b> Chương trình trong container chỉ nghe ở <code>127.0.0.1</code> thì có dùng <code>-p</code> được không?</summary>

Không. Phải cho nó nghe ở `0.0.0.0`. Với nó, `127.0.0.1` là chính container, nên khách từ ngoài vào bị từ chối. Nhiều công cụ như Vite, Flask mặc định nghe kiểu này, phải thêm `--host 0.0.0.0`.

</details>

<details>
<summary><b>Câu 24:</b> Muốn kiểm tra tên <code>db</code> ra địa chỉ nào từ trong container <code>app</code> thì gõ gì?</summary>

`docker exec app getent hosts db`. Ra một địa chỉ IP là tên đúng và cùng mạng. Không in gì ra là không tìm thấy tên.

</details>

### Khái niệm mở rộng

<details>
<summary><b>Câu 25:</b> Reverse proxy là gì?</summary>

Là máy chủ đứng ở cửa, nhận mọi yêu cầu rồi chuyển vào đúng dịch vụ bên trong.

</details>

<details>
<summary><b>Câu 26:</b> Lợi ích của việc chỉ mở cổng cho reverse proxy là gì?</summary>

Các dịch vụ khác được giấu bên trong, và chỉ cần một cổng cho nhiều dịch vụ.

</details>

<details>
<summary><b>Câu 27:</b> Cân bằng tải (load balancing) là gì?</summary>

Là chia yêu cầu cho nhiều bản giống nhau của một dịch vụ để chịu được nhiều khách hơn.

</details>

<details>
<summary><b>Câu 28:</b> Mạng <code>host</code> khác <code>bridge</code> thế nào?</summary>

Container dùng thẳng mạng của máy, không ngăn cách, nên `-p` không có tác dụng.

</details>

<details>
<summary><b>Câu 29:</b> Mạng <code>none</code> dùng khi nào?</summary>

Khi chạy việc không cần mạng và muốn cách ly hoàn toàn. Ví dụ xử lý một file không rõ nguồn gốc: `docker run --rm --network none ...` thì nó không gửi được gì đi đâu.

</details>

<details>
<summary><b>Câu 30:</b> Muốn nối container ở nhiều máy khác nhau thì dùng loại mạng nào?</summary>

`overlay`, đi cùng Docker Swarm. Compose trên một máy thì chưa cần tới. Kubernetes có cách nối mạng riêng của nó.

</details>

---

| [« Bài 4: Lưu giữ dữ liệu](./04-volumes.md) | [Về đầu trang](#bài-5-mạng-giữa-các-container-networking) | [Bài 6: Docker Compose »](./06-docker-compose.md) |
| :--- | :---: | ---: |
