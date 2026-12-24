# Bài 1: Làm quen với Docker (Docker Overview)

> **Docker · Bài 1**
>
> Chương trình chạy ngon trên máy bạn, gửi sang máy bạn cùng nhóm thì lỗi. Docker sinh ra để xóa bỏ chuyện đó. Bài này không cần biết gì trước: bạn sẽ hiểu Docker là gì, cài nó lên máy, và tự tay chạy một trang web mà không cần cài web server nào.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích Docker giải quyết vấn đề gì, bằng lời của chính bạn
- [x] Phân biệt image, container và registry
- [x] Phân biệt container với máy ảo
- [x] Cài Docker trên Windows hoặc Ubuntu, và kiểm tra đã cài đúng chưa
- [x] Chạy, xem và xóa container đầu tiên

**Bản đồ bài học:**

```mermaid
mindmap
  root((Docker))
    Vì sao cần
      Khác phiên bản
      Khác cấu hình
      Cài đặt mất công
    Ba khái niệm
      Image
      Container
      Registry
    Bên trong
      Docker client
      Docker daemon
      Khác máy ảo
    Thực hành
      Cài đặt
      hello-world
      Trang web nginx
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Học Docker là phải **gõ lệnh**. Đọc tới lệnh nào thì gõ lệnh đó, đừng đọc hết rồi mới làm.
> 2. Khi dạy, mở đầu bằng câu hỏi: "ai từng gặp cảnh máy mình chạy được mà máy bạn không chạy?" Gần như cả lớp sẽ giơ tay.
> 3. Đừng cố nhớ hết các từ mới. Ở bài này chỉ cần nhớ **ba từ**: image, container, registry.

> [!NOTE]
> **Kiến thức cần có trước:** biết mở cửa sổ dòng lệnh (Terminal, PowerShell) và gõ một lệnh. Không cần biết Linux, không cần biết lập trình.
>
> **Cách đọc khung lệnh:** dòng bắt đầu bằng `$` là lệnh bạn gõ (**không gõ dấu `$`**), các dòng còn lại là kết quả máy in ra. Dấu `...` là phần đã lược bớt.
>
> **Môi trường:** các kết quả trong bài chạy trên Docker Engine 29. Máy bạn sẽ ra mã ID, giờ giấc và dung lượng khác, điều đó bình thường.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Docker giải quyết vấn đề gì?](#1-docker-giải-quyết-vấn-đề-gì)
2. [Ba khái niệm phải nhớ](#2-ba-khái-niệm-phải-nhớ)
3. [Container khác máy ảo thế nào?](#3-container-khác-máy-ảo-thế-nào)
4. [Cài đặt Docker](#4-cài-đặt-docker)
5. [Container đầu tiên: hello-world](#5-container-đầu-tiên-hello-world)
6. [Chạy một trang web thật](#6-chạy-một-trang-web-thật)
7. [Bên trong Docker](#7-bên-trong-docker)
8. [Khi nào nên dùng Docker?](#8-khi-nào-nên-dùng-docker)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An nấu phở rất ngon. Bình xin công thức về nhà nấu lại, đúng từng bước, nhưng vị khác hẳn. Hỏi ra mới biết: nồi nhà Bình nhỏ hơn, bếp yếu hơn, nước mắm khác hiệu.

Lần sau, An không đưa công thức nữa. An đưa luôn **một chiếc xe phở**: có sẵn bếp, nồi, nước dùng, gia vị. Bình chỉ việc đẩy xe ra và mở bếp. Đẩy đi đâu thì phở cũng một vị.

![Đưa công thức thì vị khác nhau vì bếp khác nhau, đưa cả xe phở thì ở đâu cũng một vị](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/01-story.png)

Phần mềm cũng vậy. Đưa cho người khác mỗi **code** là đưa công thức. Docker giúp bạn đưa **cả chiếc xe**: code, kèm đúng phiên bản Java, đúng thư viện, đúng cấu hình.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Image** | Gói đóng sẵn: chương trình và mọi thứ nó cần để chạy | Bản mẫu của chiếc xe phở |
| **Container** | Một bản đang chạy, tạo ra từ image | Một chiếc xe đang bán ngoài phố |
| **Registry** | Kho trên mạng để tải và gửi image. Kho lớn nhất là **Docker Hub** | Bãi trưng bày các mẫu xe |
| **Docker daemon** | Chương trình chạy ngầm, làm mọi việc nặng | Người thợ trong xưởng |
| **Docker client** | Lệnh `docker` bạn gõ | Quầy tiếp nhận yêu cầu |
| **Máy chủ (host)** | Máy đang cài Docker, tức là máy bạn | Con phố cho xe đứng bán |
| **Cổng (port)** | Con số để phân biệt các chương trình trên một máy | Số phòng trong một tòa nhà |
| **Nhân (kernel)** | Phần lõi của hệ điều hành, điều khiển phần cứng | Nguồn điện nước của con phố |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4, 5, 6 | Hiểu ba khái niệm chính, cài xong Docker, chạy được trang web đầu tiên |
| **Lần hai** | 3, 8 | Phân biệt container với máy ảo, biết khi nào không cần Docker |
| **Khi ôn phỏng vấn** | 7 | Hiểu Docker làm việc thế nào ở bên trong |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Docker giải quyết vấn đề gì?

### 1.1. "Máy em chạy được mà!"

An viết một chương trình Java, dùng Java 21. Bình tải về chạy thử, máy Bình cài Java 17. Kết quả: lỗi.

An bảo Bình cài Java 21. Bình cài xong thì đồ án môn khác, vốn cần Java 17, lại hỏng. Rồi tới lượt MySQL khác phiên bản, thiếu biến môi trường, sai đường dẫn thư mục...

Code không sai. **Môi trường chạy code** mới khác nhau.

![Cùng một đoạn code, máy An chạy được, máy Bình lỗi vì khác phiên bản Java và MySQL](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/01-works-on-my-machine.png)

| Thứ hay khác nhau | Ví dụ |
| :--- | :--- |
| Phiên bản ngôn ngữ | Java 17 và Java 21 |
| Phiên bản phần mềm đi kèm | MySQL 5.7 và MySQL 8.4 |
| Hệ điều hành | Windows ở nhà, Linux trên máy chủ |
| Cấu hình | Thiếu một biến môi trường, sai một mật khẩu |

### 1.2. Cách của Docker

Docker gói **chương trình và toàn bộ môi trường của nó** vào một gói duy nhất. Máy nào có Docker thì chạy được gói đó, và chạy **giống nhau**.

Đây là ví dụ thật: chạy hai phiên bản Java trên cùng một máy, không cài phiên bản nào cả.

```console
$ docker run --rm eclipse-temurin:17-jre java -version
openjdk version "17.0.21.1" 2026-11-17
...
$ docker run --rm eclipse-temurin:21-jre java -version
openjdk version "21.0.13.1" 2026-11-17
...
```

Chưa cần hiểu lệnh, chỉ cần để ý: hai phiên bản sống cạnh nhau mà **không đụng nhau**, vì mỗi cái nằm trong một gói riêng. Lần đầu gõ, máy bạn sẽ mất một lúc để tải.

> [!IMPORTANT]
> **Docker** là công cụ giúp đóng gói một chương trình cùng mọi thứ nó cần, rồi chạy gói đó giống nhau trên mọi máy có Docker.

---

## 2. Ba khái niệm phải nhớ

### 2.1. Image, container, registry

![Registry chứa các image, tải image về máy, từ một image tạo ra nhiều container](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/01-image-container.png)

- **Image** là gói đóng sẵn. Nó nằm yên trên ổ đĩa, **không chạy** và **không thay đổi**.
- **Container** là thứ được tạo ra từ image và đang chạy (hoặc đã dừng). Từ **một** image tạo được **nhiều** container.
- **Registry** là kho image trên mạng. Mặc định Docker dùng kho [Docker Hub](https://hub.docker.com).

Nếu bạn đã học Java, có một cách nhớ rất nhanh:

| Java | Docker |
| :--- | :--- |
| Class: bản thiết kế | Image |
| Object: tạo ra từ class, mỗi object có dữ liệu riêng | Container |
| `new Student()` | `docker run` |
| Tạo nhiều object từ một class | Tạo nhiều container từ một image |

### 2.2. Đường đi của một image

```mermaid
flowchart LR
    A["Dockerfile<br/>(bản hướng dẫn đóng gói)"] -- "docker build" --> B["Image<br/>trên máy bạn"]
    B -- "docker push" --> C[("Docker Hub")]
    C -- "docker pull" --> D["Image<br/>trên máy khác"]
    D -- "docker run" --> E["Container"]
    B -- "docker run" --> F["Container"]
```

Bài này chỉ đi nửa bên phải: **tải image có sẵn về và chạy**. Tự đóng gói image của mình là nội dung của [bài 3](./03-images-and-dockerfile.md).

### 2.3. Tên của một image

Tên image có hai phần, cách nhau bằng dấu hai chấm:

| Viết | Tên | Tag (phiên bản) |
| :--- | :--- | :--- |
| `eclipse-temurin:21-jre` | `eclipse-temurin` (một bản Java miễn phí) | `21-jre` |
| `mysql:8.4` | `mysql` | `8.4` |
| `nginx` | `nginx` | Không ghi, Docker tự hiểu là `latest` |

---

## 3. Container khác máy ảo thế nào?

Nếu từng dùng VMware hay VirtualBox, bạn sẽ hỏi: "vậy container có phải là máy ảo nhỏ không?" Không phải.

![Máy ảo mang theo cả một hệ điều hành riêng, container dùng chung nhân với máy chủ nên nhẹ hơn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/01-vm-vs-container.png)

- **Máy ảo** giả lập cả một chiếc máy tính, rồi cài lên đó **một hệ điều hành đầy đủ**.
- **Container** chỉ là **một chương trình đang chạy trên máy bạn**, nhưng bị ngăn lại trong một "căn phòng" riêng. Nó **dùng chung nhân** hệ điều hành với máy chủ.

Bằng chứng: hỏi phiên bản nhân ở máy chủ, rồi hỏi ở trong một container Ubuntu.

```console
$ uname -r
6.18.44-fc-v5705
$ docker run --rm ubuntu:24.04 uname -r
6.18.44-fc-v5705
```

Hai dòng **giống hệt nhau**: container không có nhân của riêng nó. Vì không phải khởi động hệ điều hành, nó bật lên rất nhanh:

```console
$ time docker run --rm ubuntu:24.04 echo "xin chao"
xin chao

real	0m0.283s
user	0m0.023s
sys	0m0.011s
```

Dòng `real` là thời gian tạo container, chạy lệnh rồi dọn dẹp: chưa tới một giây. Một máy ảo thường mất từ vài chục giây.

| | Máy ảo | Container |
| :--- | :--- | :--- |
| Bên trong có gì | Cả hệ điều hành, có nhân riêng | Chương trình và thư viện, dùng chung nhân |
| Dung lượng | Thường vài GB trở lên | Từ vài MB tới vài trăm MB |
| Khởi động | Vài chục giây | Khoảng một giây |
| Mức ngăn cách | Rất cao | Thấp hơn, vì chung nhân |
| Dùng khi | Cần cả một hệ điều hành khác, cần cách ly thật chặt | Đóng gói và chạy chương trình |

> **Vậy trên Windows thì sao?** Đa số container là container Linux, cần nhân Linux. Vì vậy Docker Desktop lặng lẽ chạy một Linux rất nhỏ (qua WSL 2), rồi mọi container dùng chung nhân của Linux đó. Bạn không phải làm gì thêm.

Hai thứ này không loại trừ nhau. Rất nhiều máy chủ là **máy ảo**, và bên trong máy ảo đó người ta chạy **container**.

---

## 4. Cài đặt Docker

Chọn **một** trong hai cách, tùy máy của bạn.

### 4.1. Trên Windows: Docker Desktop

**Kiểm tra trước khi cài** ([yêu cầu chính thức](https://docs.docker.com/desktop/setup/install/windows-install/)):

- Windows 10 hoặc 11 bản 64-bit, đã cập nhật, RAM 8 GB.
- Đã bật **ảo hóa** (virtualization) trong BIOS. Cách xem: bấm `Ctrl + Shift + Esc` mở Task Manager, vào **Performance**, chọn **CPU**, tìm dòng **Virtualization: Enabled**.
- Đã có WSL 2. Mở PowerShell bằng quyền quản trị, gõ `wsl --install`, rồi khởi động lại máy. Có rồi thì gõ `wsl --update`.

**Các bước:**

1. Tải bộ cài ở trang [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/).
2. Chạy bộ cài, giữ nguyên các lựa chọn mặc định (dùng WSL 2).
3. Mở **Docker Desktop** từ menu Start, chấp nhận điều khoản. Chờ tới khi góc dưới bên trái báo Docker đang chạy.
4. Mở PowerShell mới và đi tới mục 4.3.

Docker Desktop miễn phí cho cá nhân, học tập và công ty nhỏ.

> [!WARNING]
> Mỗi lần khởi động lại máy, nếu gõ `docker` mà báo không kết nối được thì xem **Docker Desktop đã mở chưa**. Đây là lỗi người mới gặp nhiều nhất.

### 4.2. Trên Ubuntu: Docker Engine

Trên Linux không cần Docker Desktop. Chép lần lượt từng khối lệnh ([hướng dẫn chính thức](https://docs.docker.com/engine/install/ubuntu/)):

**Bước 1:** cho Ubuntu biết kho phần mềm của Docker ở đâu.

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

**Bước 2:** cài đặt.

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Bước 3:** cho phép tài khoản của bạn dùng `docker` mà không phải gõ `sudo`.

```bash
sudo usermod -aG docker $USER
```

Sau đó **đăng xuất rồi đăng nhập lại** (nếu dùng SSH thì thoát ra, kết nối lại).

> [!CAUTION]
> Người trong nhóm `docker` có quyền ngang với quản trị viên của máy. Trên máy học thì không sao, trên máy chủ thật thì đừng thêm tùy tiện.

### 4.3. Kiểm tra

```console
$ docker --version
Docker version 29.9.3, build 5457199
$ docker compose version
Docker Compose version v5.7.1
```

Có số phiên bản nghĩa là lệnh `docker` đã cài. Nhưng người thợ (daemon) đã chạy chưa? Phải thử lệnh ở mục 5 mới biết.

---

## 5. Container đầu tiên: hello-world

```bash
docker run hello-world
```

**Kết quả:**

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
4b7f37d0d4a7: Pull complete
Digest: sha256:fe704f4eaa009ff78060b882a15a7c2c8688b2689d50f81f4e30788ab1247a51
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

Một lệnh ngắn mà rất nhiều việc xảy ra. Docker tự kể lại bốn bước trong lời chào, viết bằng tiếng Việt là:

![Bốn bước của docker run: lệnh docker gọi daemon, daemon tải image nếu chưa có, tạo container, rồi trả kết quả về màn hình](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/01-run-steps.png)

| Dòng trên màn hình | Nghĩa là |
| :--- | :--- |
| `Unable to find image ... locally` | Máy chưa có image này. **Không phải lỗi**, chỉ là thông báo |
| `Pulling from library/hello-world` | Đang tải từ Docker Hub |
| `Status: Downloaded newer image` | Tải xong |
| `Hello from Docker!` | Container đã chạy, và đây là chữ nó in ra |

Gõ lại lệnh đó lần nữa. Lần này không còn đoạn tải, vì image đã nằm sẵn trên máy.

**Container đó giờ ở đâu?** Nó in lời chào xong thì hết việc, nên dừng lại:

```console
$ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
$ docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED                  STATUS                              PORTS     NAMES
86d44df5fed2   hello-world   "/hello"   Less than a second ago   Exited (0) Less than a second ago             clever_chatelet
```

- `docker ps` liệt kê container **đang chạy**: không có cái nào.
- `docker ps -a` (a là *all*) liệt kê **cả container đã dừng**. Cột `STATUS` ghi `Exited (0)`: đã thoát, số 0 nghĩa là bình thường, không có lỗi.
- Cột `NAMES`: bạn không đặt tên nên Docker tự nghĩ ra một cái tên vui vui.

---

## 6. Chạy một trang web thật

`nginx` là một web server nổi tiếng. Bình thường phải tải về, cài, cấu hình. Với Docker, chỉ một lệnh.

### 6.1. Chạy

```console
$ docker run -d --name web -p 8080:80 nginx
bf27533c980830667a382f62a4cff7bb0dc3d4903e33dec38d178aab7b662e14
```

Mở trình duyệt, vào **http://localhost:8080**. Bạn sẽ thấy dòng chữ **Welcome to nginx!**

> Cài Docker trên một máy ảo hay máy chủ khác thì thay `localhost` bằng địa chỉ IP của máy đó.

Đọc lệnh từng phần:

| Phần | Nghĩa |
| :--- | :--- |
| `docker run` | Tạo và chạy một container |
| `-d` | *Detached*: chạy ngầm, trả lại dòng lệnh cho bạn |
| `--name web` | Đặt tên container là `web` cho dễ gọi |
| `-p 8080:80` | Nối cổng 8080 của **máy bạn** vào cổng 80 **trong container** |
| `nginx` | Tên image |

Dòng dài ngoằng hiện ra là mã ID của container. Thấy nó là thành công.

### 6.2. Vì sao phải có -p?

Container là một căn phòng đóng kín. nginx bên trong lắng nghe ở cổng 80, nhưng **đó là cổng 80 của căn phòng**, không phải của máy bạn. `-p` mở một ô cửa nối hai bên:

![Trình duyệt vào cổng 8080 của máy, Docker chuyển vào cổng 80 trong container nginx](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/01-port.png)

> **Mẹo nhớ:** `-p NGOÀI:TRONG`. Số bên trái là cổng trên máy bạn, chọn số nào còn trống cũng được. Số bên phải do chương trình trong container quyết định.

### 6.3. Xem, dừng và xóa

```console
$ docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS                  NAMES
bf27533c9808   nginx     "/docker-entrypoint.…"   2 seconds ago   Up 2 seconds   0.0.0.0:8080->80/tcp   web
$ docker stop web
web
$ docker rm web
web
$ docker ps -a
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

Tải lại trang trên trình duyệt: không vào được nữa. Trang web biến mất sạch sẽ, máy bạn không còn dấu vết cài đặt nào, chỉ còn image nằm chờ lần sau.

```console
$ docker image ls nginx
IMAGE          ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx:latest   e2719b69dd61        160MB         42.8MB
```

Hai cột dung lượng: `DISK USAGE` là chỗ chiếm trên ổ đĩa, `CONTENT SIZE` là phần nén tải về từ mạng. Docker bản cũ chỉ có một cột tên `SIZE`. Muốn lấy lại chỗ trống thì xóa image: `docker image rm nginx`.

---

## 7. Bên trong Docker

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Hai chương trình, không phải một

Khi gõ `docker run`, lệnh `docker` **không** tự chạy container. Nó chỉ chuyển lời cho một chương trình chạy ngầm:

```mermaid
flowchart LR
    U["Bạn gõ<br/>docker run nginx"] --> C["Docker client<br/>(lệnh docker)"]
    C -- "gửi yêu cầu" --> D["Docker daemon<br/>(dockerd)"]
    D -- "chưa có image?" --> R[("Docker Hub")]
    R -- "tải về" --> D
    D --> K1["Container web"]
    D --> K2["Container db"]
```

- **Client** là lệnh `docker`: nhận lệnh, in kết quả.
- **Daemon** (`dockerd`) là chương trình chạy ngầm: tải image, tạo, dừng, xóa container.

Hiểu điều này thì bạn đọc được hai lỗi hay gặp:

| Thông báo bắt đầu bằng | Nghĩa là | Cách sửa |
| :--- | :--- | :--- |
| `failed to connect to the docker API` | Client có, nhưng daemon **chưa chạy** | Mở Docker Desktop, hoặc `sudo systemctl start docker` |
| `permission denied while trying to connect` | Daemon đang chạy, nhưng bạn **không có quyền** gọi nó | Làm bước 3 ở mục 4.2, rồi đăng nhập lại |

### 7.2. Căn phòng riêng được dựng thế nào?

Container chỉ là một chương trình bình thường, nhưng hệ điều hành cho nó đeo một "cặp kính": nó chỉ nhìn thấy những thứ trong phòng của nó. Hãy nhìn thử từ bên trong:

```console
$ docker run --rm ubuntu:24.04 hostname
2d98c1ffd17b
$ docker run --rm ubuntu:24.04 ls /home
$ docker run --rm ubuntu:24.04 bash -c "ls -d /proc/[0-9]*"
/proc/1
```

- Nó có **tên máy** riêng (một chuỗi ngẫu nhiên).
- Nó có **ổ đĩa** riêng: thư mục `/home` không có file nào của bạn. (Có thể thấy thư mục `ubuntu`, là tài khoản có sẵn trong image.)
- `/proc` là nơi Linux liệt kê các tiến trình đang chạy, mỗi tiến trình một số. Bên trong chỉ có vài số nhỏ của chính lệnh vừa gõ, dù máy thật đang chạy hàng chục, hàng trăm tiến trình.

Linux có sẵn hai tính năng làm việc này, và Docker dùng lại chúng:

| Tính năng của Linux | Trả lời câu hỏi | Ví dụ |
| :--- | :--- | :--- |
| **Namespaces** | Container được **nhìn thấy** gì? | Tiến trình, mạng, ổ đĩa của riêng nó |
| **Cgroups** | Container được **dùng** bao nhiêu? | Tối đa 512 MB RAM, một nửa CPU |

### 7.3. Phá trong phòng, ngoài không sao

```console
$ docker run --rm ubuntu:24.04 bash -c "mv /usr/bin/ls /tmp; ls"
bash: line 1: ls: command not found
$ docker run --rm ubuntu:24.04 ls -d /tmp
/tmp
```

Lệnh đầu cố tình giấu chương trình `ls` đi chỗ khác, nên container đó không gọi được `ls` nữa. Lệnh sau tạo một container **mới** từ cùng image: `ls` vẫn chạy bình thường. Mỗi container có một bản riêng để sửa, còn image thì không bao giờ bị đụng tới.

---

## 8. Khi nào nên dùng Docker?

| Tình huống | Có nên dùng Docker? |
| :--- | :--- |
| Cả nhóm cần chung một phiên bản MySQL, Redis | **Có.** Mỗi người gõ một lệnh là giống nhau |
| Đưa ứng dụng web lên máy chủ | **Có.** Chạy ở máy bạn thế nào thì lên máy chủ thế đó |
| Thử một phần mềm lạ rồi xóa sạch | **Có** |
| Chạy test tự động mỗi khi có người đẩy code | **Có** |
| Mới học Java, viết chương trình in ra màn hình | **Không cần.** Cài JDK là đủ, thêm Docker chỉ thêm rối |
| Ứng dụng có cửa sổ giao diện trên Windows | **Thường là không.** Docker hợp với chương trình chạy ngầm và web |

**Docker không làm được những việc sau**, dù nhiều người tưởng là được:

- Không làm code chạy nhanh hơn.
- Không tự sửa lỗi trong code. Code sai thì vào container vẫn sai, chỉ là sai **giống nhau** ở mọi máy.
- Không tự sao lưu dữ liệu. Xóa container là mất dữ liệu bên trong ([bài 2, mục 8](./02-containers.md#8-xóa-container-là-mất-dữ-liệu)).

---

## 9. Đoán kết quả

### 9.1. Còn lại mấy container?

```bash
docker run hello-world
docker run hello-world
docker ps
docker ps -a
```

Giả sử lúc đầu máy chưa có container nào. Hai lệnh cuối, mỗi lệnh liệt kê mấy container?

<details>
<summary><b>Xem đáp án</b></summary>

`docker ps` ra **0**, `docker ps -a` ra **2**.

Mỗi lần `docker run` là tạo một container **mới**, không dùng lại cái cũ. Cả hai đều in xong rồi dừng, nên chỉ thấy khi thêm `-a`.

</details>

### 9.2. Vào địa chỉ nào?

```bash
docker run -d -p 3000:80 nginx
```

Muốn xem trang web thì vào `localhost:3000` hay `localhost:80`?

<details>
<summary><b>Xem đáp án</b></summary>

`localhost:3000`. Số bên trái là cổng trên máy bạn, số bên phải là cổng trong container.

</details>

### 9.3. Có tải lại không?

Máy đã có image `nginx`. Bạn xóa hết container rồi gõ `docker run -d nginx`. Docker có tải lại từ mạng không?

<details>
<summary><b>Xem đáp án</b></summary>

Không. Xóa container không xóa image. Docker thấy image có sẵn trên máy thì dùng luôn, rút mạng ra vẫn chạy được.

</details>

---

## 10. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | `failed to connect to the docker API` | Chưa mở Docker Desktop, hoặc daemon chưa chạy |
| 2 | `permission denied` trên Ubuntu | Chưa thêm tài khoản vào nhóm `docker`, hoặc thêm rồi mà chưa đăng nhập lại |
| 3 | Tưởng `Unable to find image locally` là lỗi | Chỉ là thông báo, Docker tự tải ngay sau đó |
| 4 | Chạy nginx rồi mà trình duyệt không vào được | Quên `-p`, hoặc vào nhầm số cổng |
| 5 | Viết ngược `-p 80:8080` | Nhớ là `NGOÀI:TRONG` |
| 6 | `docker ps` trống nên tưởng container bị xóa | Nó chỉ đã dừng. Thêm `-a` để thấy |
| 7 | Nghĩ container là máy ảo nhỏ | Container dùng chung nhân với máy chủ, không có nhân riêng |
| 8 | Nhầm image với container | Image là khuôn, nằm yên. Container là bản tạo ra để chạy |
| 9 | Đặt `-d` hay `-p` **sau** tên image | Mọi thứ sau tên image là lệnh gửi vào trong container. Tùy chọn phải đứng **trước** tên image |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **Docker** đóng gói chương trình cùng mọi thứ nó cần, để chạy giống nhau trên mọi máy.
> - **Image** là gói đóng sẵn, không thay đổi. **Container** là bản chạy tạo ra từ image. **Registry** là kho image, mặc định là Docker Hub.
> - **Container không phải máy ảo.** Nó là một chương trình bị ngăn riêng, dùng chung nhân với máy chủ, nên nhẹ và nhanh.
> - `docker run` gồm: tìm image, tải nếu chưa có, tạo container, chạy.
> - `-p NGOÀI:TRONG` để truy cập được vào chương trình trong container.
> - Lệnh `docker` chỉ là người chuyển lời. **Docker daemon** mới làm việc.

| Lệnh | Việc |
| :--- | :--- |
| `docker run <image>` | Tạo và chạy một container |
| `docker run -d --name web -p 8080:80 nginx` | Chạy ngầm, đặt tên, mở cổng |
| `docker ps` / `docker ps -a` | Xem container đang chạy / tất cả |
| `docker stop web` | Dừng |
| `docker rm web` | Xóa container |
| `docker image ls` | Xem image có trên máy |

**Trả lời phỏng vấn trong 30 giây:** *"Docker là công cụ đóng gói ứng dụng cùng môi trường chạy của nó vào một image. Từ image đó em tạo ra container chạy giống nhau trên mọi máy, nên tránh được chuyện máy em chạy được mà máy khác thì không. Khác với máy ảo, container dùng chung nhân hệ điều hành với máy chủ nên nhẹ và khởi động nhanh, đổi lại mức cách ly thấp hơn. Image được lưu và chia sẻ qua registry như Docker Hub."*

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự gõ trước, bí quá 5 phút thì mở gợi ý. Làm xong nhớ dọn dẹp bằng `docker stop` và `docker rm`.

### 12.1. Dễ: Hai trang web cùng lúc

Chạy **hai** container nginx cùng lúc, tên `web1` và `web2`. Xem được `web1` ở cổng 8081 và `web2` ở cổng 8082.

<details>
<summary><b>Gợi ý</b></summary>

Trong container, cả hai nginx đều nghe cổng 80. Chỉ cần cổng **bên ngoài** khác nhau.

</details>

<details>
<summary><b>Lời giải</b></summary>

```console
$ docker run -d --name web1 -p 8081:80 nginx
d67be2e8d8b951e0e61b1357cc5b0f3ed31c8d29830ab7877a79d2538c3ec506
$ docker run -d --name web2 -p 8082:80 nginx
1331fa0a313f089f20b870a12af62eb0f5c6e640a60afe81a0006d78dc645fae
$ docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
NAMES     STATUS                  PORTS
web2      Up Less than a second   0.0.0.0:8082->80/tcp
web1      Up Less than a second   0.0.0.0:8081->80/tcp
```

Hai container cùng dùng cổng 80 mà không tranh nhau, vì mỗi container có mạng riêng. (`--format` chỉ để bảng gọn hơn, gõ `docker ps` cũng được.)

Dọn dẹp: `docker stop web1 web2` rồi `docker rm web1 web2`.

</details>

### 12.2. Vừa: Thử một ngôn ngữ chưa cài

Giả sử máy bạn chưa cài JDK. Hãy dùng image `eclipse-temurin:21-jdk` để mở **JShell** (công cụ gõ Java và xem kết quả ngay), rồi tính `21 * 2`.

<details>
<summary><b>Gợi ý</b></summary>

Lệnh cần chạy bên trong là `jshell`. Vì bạn muốn **gõ phím vào** container nên cần thêm `-it`. Thêm `--rm` để container tự xóa khi thoát.

</details>

<details>
<summary><b>Lời giải</b></summary>

```bash
docker run -it --rm eclipse-temurin:21-jdk jshell
```

```text
|  Welcome to JShell -- Version 21.0.13.1
|  For an introduction type: /help intro

jshell> 21 * 2
$1 ==> 42

jshell> "docker".toUpperCase()
$2 ==> "DOCKER"
```

Gõ `/exit` để thoát. Container tự xóa, máy bạn vẫn không có JDK nào được cài.

</details>

### 12.3. Khó: Tìm bằng chứng

Bạn của bạn nói: "container `ubuntu` là một máy Ubuntu thật thu nhỏ". Hãy tìm **hai bằng chứng** bằng lệnh để chứng minh câu đó chưa đúng.

<details>
<summary><b>Gợi ý</b></summary>

Một máy Ubuntu thật có nhân riêng, và khi bật lên có hàng chục tiến trình chạy ngầm. Container thì sao? Xem lại [mục 3](#3-container-khác-máy-ảo-thế-nào) và [mục 7.2](#72-căn-phòng-riêng-được-dựng-thế-nào).

</details>

<details>
<summary><b>Lời giải</b></summary>

1. **Không có nhân riêng.** `docker run --rm ubuntu:24.04 uname -r` in ra đúng phiên bản nhân của máy chủ. (Trên Windows, đó là nhân của WSL 2, tên có chữ `microsoft`.)
2. **Không có tiến trình hệ thống nào.** Xem tiến trình số 1, tức là chương trình khởi động đầu tiên:

```console
$ docker run --rm ubuntu:24.04 cat /proc/1/comm
cat
```

Tiến trình số 1 chính là lệnh `cat` vừa gõ. Trên máy Ubuntu thật, số 1 là `systemd`, chương trình bật cả hệ điều hành lên.

Image `ubuntu` chỉ chứa **các file** của Ubuntu (lệnh `bash`, `ls`, `apt`...), không phải một máy Ubuntu đang chạy.

</details>

---

## 13. Câu hỏi ôn tập

### Vấn đề và khái niệm

<details>
<summary><b>Câu 1:</b> Docker giải quyết vấn đề gì?</summary>

Chuyện chương trình chạy được ở máy này mà lỗi ở máy khác, do môi trường khác nhau. Docker gói chương trình cùng mọi thứ nó cần để chạy giống nhau ở mọi nơi.

</details>

<details>
<summary><b>Câu 2:</b> Image là gì?</summary>

Là gói đóng sẵn gồm chương trình, thư viện và cấu hình. Nó nằm yên trên ổ đĩa và không thay đổi.

</details>

<details>
<summary><b>Câu 3:</b> Container là gì?</summary>

Là một bản chạy được tạo ra từ image. Một image tạo được nhiều container độc lập với nhau.

</details>

<details>
<summary><b>Câu 4:</b> Registry là gì? Kho mặc định của Docker tên gì?</summary>

Là kho trên mạng để lưu và chia sẻ image. Kho mặc định là Docker Hub.

</details>

<details>
<summary><b>Câu 5:</b> So sánh image và container với hai khái niệm trong Java.</summary>

Image giống class, container giống object. `docker run` giống `new`.

</details>

<details>
<summary><b>Câu 6:</b> Trong <code>mysql:8.4</code>, phần nào là tên, phần nào là tag?</summary>

`mysql` là tên image, `8.4` là tag chỉ phiên bản. Cùng một tên có thể có nhiều tag: `mysql:8.0`, `mysql:8.4`. Khác tag là khác phiên bản, nên tải về là hai image riêng.

</details>

<details>
<summary><b>Câu 7:</b> Không ghi tag thì Docker dùng tag nào?</summary>

Dùng tag `latest`. Vì vậy `docker run mysql` hôm nay và năm sau có thể ra hai phiên bản khác nhau. Làm đồ án nên ghi rõ tag.

</details>

### Container và máy ảo

<details>
<summary><b>Câu 8:</b> Khác biệt lớn nhất giữa container và máy ảo là gì?</summary>

Máy ảo có hệ điều hành và nhân riêng. Container dùng chung nhân với máy chủ.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao container khởi động nhanh hơn máy ảo?</summary>

Vì nó không phải khởi động cả một hệ điều hành, chỉ chạy một chương trình.

</details>

<details>
<summary><b>Câu 10:</b> Máy ảo hơn container ở điểm nào?</summary>

Cách ly chặt hơn, và chạy được một hệ điều hành khác hẳn với máy chủ.

</details>

<details>
<summary><b>Câu 11:</b> Dùng lệnh nào để chứng minh container dùng chung nhân với máy chủ?</summary>

So kết quả `uname -r` trên máy chủ với `docker run --rm ubuntu:24.04 uname -r`. Hai kết quả giống nhau.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao Docker Desktop trên Windows cần WSL 2?</summary>

Container Linux cần nhân Linux. WSL 2 cung cấp nhân đó để các container dùng chung.

</details>

<details>
<summary><b>Câu 13:</b> Container và máy ảo có dùng chung được không?</summary>

Có. Rất nhiều hệ thống chạy container bên trong máy ảo. Ví dụ thuê một máy chủ ảo (VPS) rồi cài Docker lên đó. Máy ảo lo chia máy thật, container lo đóng gói ứng dụng.

</details>

### Lệnh cơ bản

<details>
<summary><b>Câu 14:</b> <code>docker run hello-world</code> làm những việc gì?</summary>

Tìm image trên máy, tải từ Docker Hub nếu chưa có, tạo container, chạy và in kết quả.

</details>

<details>
<summary><b>Câu 15:</b> <code>Unable to find image 'nginx:latest' locally</code> có phải là lỗi không?</summary>

Không. Docker báo máy chưa có image và sẽ tự tải ngay sau đó.

</details>

<details>
<summary><b>Câu 16:</b> <code>docker ps</code> khác <code>docker ps -a</code> ở điểm nào?</summary>

`docker ps` chỉ hiện container đang chạy, thêm `-a` thì hiện cả container đã dừng.

</details>

<details>
<summary><b>Câu 17:</b> Tùy chọn <code>-d</code> nghĩa là gì?</summary>

Chạy ngầm (detached), trả lại dòng lệnh cho bạn gõ tiếp. Không có nó thì cửa sổ dòng lệnh bị log của chương trình chiếm, đóng cửa sổ là container có thể dừng theo. Muốn xem log sau đó thì gõ `docker logs`.

</details>

<details>
<summary><b>Câu 18:</b> Trong <code>-p 8080:80</code>, số nào là cổng trên máy bạn?</summary>

Số bên trái, 8080. Số bên phải là cổng trong container. Mẹo nhớ: đọc từ ngoài vào trong. Gõ `localhost:8080` trên trình duyệt là được chuyển vào cổng 80 của container.

</details>

<details>
<summary><b>Câu 19:</b> Quên <code>-p</code> khi chạy nginx thì chuyện gì xảy ra?</summary>

nginx vẫn chạy, nhưng trình duyệt trên máy bạn vào `localhost` không tới được.

</details>

<details>
<summary><b>Câu 20:</b> <code>Exited (0)</code> nghĩa là gì?</summary>

Container đã chạy xong và thoát bình thường, không có lỗi. Số khác 0 mới là có chuyện, ví dụ `Exited (1)` là chương trình bị lỗi. Khi đó đọc `docker logs`.

</details>

<details>
<summary><b>Câu 21:</b> Xóa container có xóa image không?</summary>

Không. Image vẫn còn trên máy. Muốn xóa phải dùng `docker image rm`.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao phải viết tùy chọn trước tên image?</summary>

Mọi thứ sau tên image được coi là lệnh chạy bên trong container, không phải tùy chọn của Docker.

</details>

### Bên trong Docker

<details>
<summary><b>Câu 23:</b> Docker client và Docker daemon khác nhau thế nào?</summary>

Client là lệnh `docker`, nhận lệnh và chuyển lời. Daemon chạy ngầm, trực tiếp tải image và quản lý container.

</details>

<details>
<summary><b>Câu 24:</b> <code>failed to connect to the docker API</code> thường do đâu?</summary>

Docker daemon chưa chạy. Mở Docker Desktop, hoặc `sudo systemctl start docker` trên Linux.

</details>

<details>
<summary><b>Câu 25:</b> <code>permission denied</code> trên Ubuntu thì sửa thế nào?</summary>

Thêm tài khoản vào nhóm `docker` bằng `sudo usermod -aG docker $USER`, rồi đăng xuất và đăng nhập lại.

</details>

<details>
<summary><b>Câu 26:</b> Namespaces dùng để làm gì?</summary>

Giới hạn những gì container nhìn thấy: tiến trình, mạng, ổ đĩa, tên máy của riêng nó.

</details>

<details>
<summary><b>Câu 27:</b> Cgroups dùng để làm gì?</summary>

Giới hạn tài nguyên container được dùng, như RAM và CPU. Ví dụ `docker run --memory 512m --cpus 1`. Không đặt thì một container có thể ăn hết tài nguyên của cả máy.

</details>

<details>
<summary><b>Câu 28:</b> Trong một container Ubuntu, tiến trình số 1 là gì?</summary>

Là chính lệnh bạn đưa cho container chạy, không phải `systemd` như trên một máy Ubuntu thật.

</details>

### Vận dụng

<details>
<summary><b>Câu 29:</b> Cho một trường hợp không cần dùng Docker.</summary>

Mới học lập trình, viết chương trình in ra màn hình. Cài công cụ của ngôn ngữ đó là đủ.

</details>

<details>
<summary><b>Câu 30:</b> Đưa code vào Docker rồi thì code có hết lỗi không?</summary>

Không. Docker chỉ làm môi trường giống nhau. Code sai thì vẫn sai, và sai giống nhau ở mọi máy.

</details>

---

| [« Phần System Design: Race Condition](../../system-design/01-race-condition.md) | [Về đầu trang](#bài-1-làm-quen-với-docker-docker-overview) | [Bài 2: Làm việc với container »](./02-containers.md) |
| :--- | :---: | ---: |
