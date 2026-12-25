# Bài 9: Đưa lên máy chủ và tự động hóa (Deployment and CI/CD)

> **Docker · Bài 9**
>
> Bài cuối đưa dự án của bạn ra khỏi máy tính cá nhân. Bạn sẽ phát hành image có số phiên bản, chạy nó trên máy chủ mà **không cần chép code lên**, cập nhật bản mới, và khi bản mới bị lỗi thì **quay lui bằng một lệnh**. Sau cùng, để GitHub làm thay bạn tất cả những việc đó.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể được đường đi của code, từ máy bạn tới máy chủ
- [x] Đặt phiên bản cho image để luôn biết đang chạy bản nào
- [x] Chuẩn bị một máy chủ và chạy dự án trên đó
- [x] Cập nhật và quay lui an toàn, có kịch bản tự động
- [x] Viết một quy trình CI/CD bằng GitHub Actions
- [x] Biết nên học gì tiếp sau Docker

**Bản đồ bài học:**

```mermaid
mindmap
  root((Triển khai))
    Phát hành
      Tên image
      Phiên bản
      Registry
    Máy chủ
      Cài đặt
      Tường lửa
      HTTPS
    Cập nhật
      Bản mới
      Quay lui
      Sao lưu
    Tự động
      GitHub Actions
      Secrets
    Học tiếp
      Kubernetes
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chưa có máy chủ thì dùng một **máy ảo Ubuntu** trên máy bạn, các bước giống hệt.
> 2. Khi dạy, cố tình phát hành một bản lỗi trước cả lớp rồi quay lui. Thấy được cứu trong vài giây thì ai cũng nhớ vì sao phải đánh số phiên bản.
> 3. Làm tay thành thạo rồi mới tự động hóa. Tự động hóa một việc bạn chưa hiểu thì lúc hỏng không biết sửa ở đâu.

> [!NOTE]
> **Kiến thức cần có trước:** dự án ở [bài 7](./07-full-stack-project.md), đẩy image ở [bài 3, mục 10](./03-images-and-dockerfile.md#10-tag-và-đẩy-lên-docker-hub), và biết dùng Git ở mức cơ bản.
>
> **Cách đọc khung lệnh:** dòng bắt đầu bằng `$` là lệnh bạn gõ (**không gõ dấu `$`**), các dòng còn lại là kết quả máy in ra. Dấu `...` là phần đã lược bớt.
>
> **Phần nào đã chạy thử:** mục 2, 5 và 6 chạy thật, với một kho image nội bộ thay cho Docker Hub. Mục 4 (máy chủ, HTTPS) và mục 7 (GitHub Actions) là mẫu viết theo tài liệu chính thức, **chưa chạy kiểm tra** kèm bài.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Đường đi của code](#1-đường-đi-của-code)
2. [Phát hành image có phiên bản](#2-phát-hành-image-có-phiên-bản)
3. [File Compose cho máy chủ](#3-file-compose-cho-máy-chủ)
4. [Chuẩn bị máy chủ](#4-chuẩn-bị-máy-chủ)
5. [Cập nhật và quay lui](#5-cập-nhật-và-quay-lui)
6. [Sao lưu tự động](#6-sao-lưu-tự-động)
7. [Để GitHub làm thay bạn](#7-để-github-làm-thay-bạn)
8. [Sau Docker thì học gì?](#8-sau-docker-thì-học-gì)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An mở thêm chi nhánh ở thành phố khác. Lần đầu, An lái xe chở từng cái nồi tới, lắp ráp cả ngày, thiếu cái muôi phải quay về lấy.

Lần sau An làm khác. Xưởng đóng sẵn xe, sơn **số đời** lên hông: đời 1.0, đời 1.1. Chi nhánh chỉ việc gọi: "Giao cho tôi **đời 1.1**." Hôm đời 1.1 bị hỏng bếp, chi nhánh gọi lại: "Đổi về **đời 1.0**", và nửa phút sau lại bán bình thường.

![Xưởng đóng xe có số đời, bãi xe lưu mọi đời, chi nhánh gọi đời nào nhận đời đó, hỏng thì đổi về đời cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/09-story.png)

Xưởng là máy build. Bãi xe là **registry**. Số đời là **tag**. Chi nhánh là **máy chủ**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Triển khai (deploy)** | Đưa ứng dụng lên nơi người dùng thật sử dụng | Mở chi nhánh |
| **Máy chủ, VPS** | Máy tính thuê trên mạng, bật cả ngày | Mặt bằng thuê |
| **Phát hành (release)** | Chốt một bản và đánh số | Đóng xe đời 1.1 |
| **Quay lui (rollback)** | Trở về bản trước đó | Đổi về đời 1.0 |
| **CI** | Mỗi lần đẩy code, máy tự build và kiểm tra | Dây chuyền tự động trong xưởng |
| **CD** | Tự đưa bản đã kiểm tra lên máy chủ | Xe tự giao tới chi nhánh |
| **HTTPS** | Kết nối được mã hóa, có ổ khóa trên trình duyệt | Phong bì dán kín |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 5 | Hiểu đường đi, phát hành và cập nhật được |
| **Lần hai** | 4, 6 | Chuẩn bị máy chủ thật, sao lưu tự động |
| **Khi ôn phỏng vấn** | 7, 8 | Trình bày CI/CD, biết bước tiếp theo sau Docker |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Đường đi của code

![Code đẩy lên GitHub, máy CI build image, đẩy lên registry, máy chủ tải về chạy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/09-pipeline.png)

| Chặng | Việc | Kết quả |
| :---: | :--- | :--- |
| 1 | Bạn đẩy code lên GitHub | Mã nguồn |
| 2 | Máy build chạy `docker build` | Image có số phiên bản |
| 3 | `docker push` lên registry | Image nằm trong kho |
| 4 | Máy chủ `docker compose pull` rồi `up -d` | Ứng dụng chạy |

**Điều quan trọng nhất của cả hình:** máy chủ **không có mã nguồn**, không có JDK, không có Maven. Nó chỉ tải image về chạy. Image đã kiểm tra ở máy build **chính là** image chạy trên máy chủ, không build lại lần nào nữa.

---

## 2. Phát hành image có phiên bản

### 2.1. Đặt tag thế nào?

| Cách đặt | Ví dụ | Nhận xét |
| :--- | :--- | :--- |
| Số phiên bản | `an2005/pho-api:1.2.0` | Dễ đọc, dễ nói chuyện. **Nên dùng** |
| Mã commit Git | `an2005/pho-api:3f9c2a1` | Biết chính xác từ đoạn code nào. Hợp với CI |
| `latest` | `an2005/pho-api:latest` | Không biết đang chạy bản nào, **không quay lui được** |

Số phiên bản thường có ba phần, **lớn.nhỏ.vá**: `1.2.0` lên `1.2.1` là sửa lỗi, lên `1.3.0` là thêm tính năng, lên `2.0.0` là có thay đổi khiến cách dùng cũ không còn chạy.

> [!IMPORTANT]
> **Đã phát hành thì không ghi đè.** Sửa một chữ cũng phải ra số mới. Nếu tag `1.0` hôm nay khác `1.0` hôm qua thì quay lui về `1.0` chẳng còn ý nghĩa gì.

### 2.2. Build và đẩy

Trong thư mục dự án (`an2005` là tên tài khoản Docker Hub ví dụ, hãy thay bằng của bạn):

```bash
docker login
docker build -t an2005/pho-api:1.0 ./api
docker build -t an2005/pho-web:1.0 ./web
docker push an2005/pho-api:1.0
docker push an2005/pho-web:1.0
```

> Máy bạn dùng chip ARM (Mac đời mới) còn máy chủ dùng chip Intel/AMD thì phải build cho đúng loại: `docker buildx build --platform linux/amd64 -t ... --push .`. Không thì lên máy chủ sẽ gặp lỗi `exec format error`.

---

## 3. File Compose cho máy chủ

Trên máy bạn, Compose dùng `build:`. Trên máy chủ, thay bằng `image:` có phiên bản. Phiên bản lấy từ biến `TAG`, để đổi bản mà không phải sửa file.

File `compose.yaml` **trên máy chủ**:

```yaml
name: pho                                      # tên project, không phụ thuộc tên thư mục

services:
  web:
    image: an2005/pho-web:1.0
    restart: unless-stopped
    ports:
      - "80:80"
    depends_on:
      api:
        condition: service_healthy
    networks: [front]

  api:
    image: an2005/pho-api:${TAG:?chua dat TAG}
    restart: unless-stopped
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
      retries: 5
    networks: [front, back]

  db:
    image: mysql:8.4
    restart: unless-stopped
    stop_grace_period: 1m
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

File `.env` trên máy chủ:

```text
TAG=1.0
DB_PASSWORD=doi-mat-khau-nay
DB_ROOT_PASSWORD=doi-ca-mat-khau-nay
```

Cả máy chủ chỉ cần **ba file**: `compose.yaml`, `.env`, `db/init.sql`. (Thêm phần giới hạn RAM, log, bảo mật ở [bài 8, mục 6](./08-production-and-troubleshooting.md#6-file-compose-cho-máy-chủ-thật) cho đầy đủ.)

---

## 4. Chuẩn bị máy chủ

### 4.1. Các bước

1. **Thuê hoặc tạo** một máy Ubuntu. Để tập thì máy ảo là đủ, 2 GB RAM trở lên.
2. **Cài Docker** theo [bài 1, mục 4.2](./01-overview.md#42-trên-ubuntu-docker-engine).
3. **Đăng nhập bằng khóa SSH**, tắt đăng nhập bằng mật khẩu.
4. Tạo thư mục và chép ba file lên:

```bash
ssh an@dia-chi-may-chu "sudo mkdir -p /opt/pho-app && sudo chown an /opt/pho-app"
scp -r compose.yaml .env db an@dia-chi-may-chu:/opt/pho-app/
```

5. Chạy:

```bash
ssh an@dia-chi-may-chu
cd /opt/pho-app
chmod 600 .env                # chỉ mình bạn đọc được file mật khẩu
docker compose up -d --wait
```

Chữ `--wait` ở cuối khiến lệnh chỉ báo xong khi mọi service đã khỏe. Thấy báo lỗi thì xem ngay `docker compose ps` để biết service nào hỏng, rồi `docker compose logs TÊN` để biết vì sao. Từ lần sau, cập nhật bản mới chỉ cần chép lại `compose.yaml` nếu nó thay đổi, không phải làm lại từ đầu.

### 4.2. Bẫy tường lửa

> [!CAUTION]
> Trên Ubuntu, bạn bật tường lửa `ufw` và chỉ cho phép cổng 80. Nhưng nếu trong Compose có `ports: "3306:3306"` thì cổng 3306 **vẫn mở ra Internet**. Docker chuyển gói tin đi trước khi luật của `ufw` kịp xét tới ([tài liệu chính thức](https://docs.docker.com/engine/network/packet-filtering-firewalls/)).

Vì vậy đừng trông cậy vào `ufw` để che cổng của container. Hãy **không viết `ports`** cho thứ không cần mở, hoặc gắn với `127.0.0.1`. Nếu nhà cung cấp có tường lửa riêng ngoài máy chủ thì bật thêm.

Cần xem database trên máy chủ từ Workbench ở nhà? Mở cổng `127.0.0.1:3307:3306` rồi đi qua đường hầm SSH: Workbench có sẵn kiểu kết nối **Standard TCP/IP over SSH**.

### 4.3. Tên miền và HTTPS

Trang web thật phải có HTTPS. Cách ít việc nhất là đặt **Caddy** ở cửa: nó tự xin và tự gia hạn chứng chỉ miễn phí. Trỏ tên miền về địa chỉ máy chủ, rồi thêm:

```yaml
  caddy:
    image: caddy:2
    restart: unless-stopped
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy-data:/data          # nơi giữ chứng chỉ, đừng để mất
    networks: [front]
```

File `Caddyfile` chỉ có ba dòng:

```text
phocuaan.example.com {
    reverse_proxy web:80
}
```

Khi đó bỏ `ports` của `web`, và khai báo thêm volume `caddy-data` ở cuối file.

---

## 5. Cập nhật và quay lui

### 5.1. Lần đầu lên máy chủ

```console
$ docker compose up -d --wait
Volume pho_db-data Created
Network pho_front Created
Network pho_back Created
Container pho-db-1 Healthy
Container pho-api-1 Healthy
Container pho-web-1 Healthy
```

```console
$ curl -s localhost:8080/api/feedback
served by 3364e0733f9f
1. Phở ngon, nước trong
```

(Trong ví dụ, máy thử dùng cổng 8080 thay cho 80.)

`--wait` rất đáng nhớ: lệnh chỉ kết thúc khi mọi service đã **khỏe**, và trả về lỗi nếu có cái không khỏe. Nhờ nó mà viết được kịch bản tự động.

### 5.2. Bản mới bị lỗi

Lập trình viên phát hành bản `1.1`, nhưng lỡ đổi tên biến `DB_PASSWORD` thành `DB_PASS` trong code. Lên máy chủ:

```console
$ sed -i "s/^TAG=.*/TAG=1.1/" .env
$ docker compose up -d --wait
Image an2005/pho-api:1.1 Pulled
Container pho-web-1 Running
Container pho-api-1 Recreated
Container pho-db-1 Healthy
Container pho-api-1 Started
Container pho-api-1 Error dependency api failed to start
dependency failed to start: container pho-api-1 is unhealthy
$ curl -s -o /dev/null -w "%{http_code}\n" localhost:8080/api/feedback
504
```

(`sed` ở đây chỉ để sửa dòng `TAG` trong `.env`, mở file sửa tay cũng được.)

`--wait` báo lỗi, và khách đang nhận mã `502` hoặc `504`: nginx còn sống nhưng không gọi được `api`. **Đừng sửa lỗi ngay lúc này.** Việc đầu tiên là cho khách dùng lại được: quay về bản cũ.

```console
$ sed -i "s/^TAG=.*/TAG=1.0/" .env
$ docker compose up -d --wait
Container pho-api-1 Recreated
Container pho-web-1 Healthy
Container pho-api-1 Healthy
Container pho-db-1 Healthy
```

```console
$ curl -s -o /dev/null -w "%{http_code}\n" localhost:8080/api/feedback
200
```

![Bản 1.0 chạy tốt, lên bản 1.1 bị lỗi, đổi lại TAG về 1.0 là chạy lại như cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/docker/09-rollback.png)

Chỉ đổi một con số. Khách dùng lại bình thường, còn bạn có cả buổi để tìm lỗi trong bản `1.1` bằng `docker logs`.

### 5.3. Kịch bản tự quay lui

Con người hay quên, nhất là lúc cuống. Hãy viết thành file `deploy.sh`:

```bash
#!/bin/bash
# Cách dùng: ./deploy.sh 1.2
set -e
NEW=$1
OLD=$(grep '^TAG=' .env | cut -d= -f2)

set_tag() { sed -i "s/^TAG=.*/TAG=$1/" .env; }

reload_web() { docker compose exec -T web nginx -s reload 2>/dev/null || true; }

TAG=$NEW docker compose pull --quiet      # tải trước, gõ sai số phiên bản thì dừng ở đây
set_tag "$NEW"

if docker compose up -d --wait; then
    reload_web
    echo "OK: dang chay ban $NEW"
else
    echo "LOI: quay lai ban $OLD"
    docker compose logs api | grep -m 1 Exception || true      # in một dòng manh mối
    set_tag "$OLD"
    docker compose up -d --wait
    reload_web
    exit 1
fi
```

Đọc theo từng khối: nhớ bản cũ, tải bản mới về, đổi số phiên bản, chạy và chờ. Khỏe thì báo OK. Không khỏe thì in một dòng log làm manh mối, rồi tự quay về bản cũ.

`nginx -s reload` cho nginx tra lại địa chỉ của `api` (container mới có thể có IP mới, như đã gặp ở [bài 7, mục 4.1](./07-full-stack-project.md#41-từ-một-thành-ba)). Khác với `restart`, `reload` không làm rớt khách đang kết nối.

Thử với bản lỗi, rồi với bản đã sửa `1.2`:

```console
$ ./deploy.sh 1.1
Image an2005/pho-web:1.0 Pulled
Image mysql:8.4 Pulled
Image an2005/pho-api:1.1 Pulled
Container pho-api-1 Recreated
Container pho-db-1 Healthy
Container pho-api-1 Started
Container pho-api-1 Error dependency api failed to start
dependency failed to start: container pho-api-1 is unhealthy
LOI: quay lai ban 1.0
api-1  | Exception in thread "main" java.sql.SQLInvalidAuthorizationSpecException: Could not connect to address=(host=db)(port=3306)(type=master) : (conn=49) Access denied for user 'app'@'172.19.0.3' (using password: NO)
Container pho-api-1 Recreated
Container pho-db-1 Healthy
Container pho-api-1 Healthy
Container pho-web-1 Healthy
```
```console
$ ./deploy.sh 1.2
Image an2005/pho-api:1.2 Pulled
Image mysql:8.4 Pulled
Image an2005/pho-web:1.0 Pulled
Container pho-api-1 Recreated
Container pho-db-1 Healthy
Container pho-api-1 Healthy
Container pho-web-1 Healthy
OK: dang chay ban 1.2
```

```console
$ curl -s localhost:8080/api/feedback
phien ban 1.2, served by 820107d3fbb6
1. Phở ngon, nước trong
$ grep TAG .env
TAG=1.2
```

Còn gõ nhầm một phiên bản không tồn tại thì sao?

```console
$ ./deploy.sh 9.9
Image an2005/pho-web:1.0 Pulled
Image mysql:8.4 Pulled
Image an2005/pho-api:9.9 Error failed to resolve reference "docker.io/an2005/pho-api:9.9": docker.io/an2005/pho-api:9.9: not found
Error response from daemon: failed to resolve reference "docker.io/an2005/pho-api:9.9": docker.io/an2005/pho-api:9.9: not found
```
```console
$ grep TAG .env
TAG=1.2
```

Kịch bản dừng ngay ở bước tải, chưa đụng gì tới hệ thống đang chạy.

### 5.4. Khách có bị gián đoạn không?

Có, một chút. Với cách trên, `api` cũ bị tắt rồi `api` mới mới khởi động, nên có **vài giây** khách gặp lỗi. Với đa số dự án nhỏ, cập nhật vào lúc vắng khách là chấp nhận được. Muốn **không gián đoạn** thì phải chạy bản mới song song với bản cũ, chờ khỏe rồi mới chuyển khách sang. Compose không tự làm việc này, còn Kubernetes và Swarm thì có sẵn (mục 8).

### 5.5. Database thì không quay lui dễ vậy

Đổi `TAG` chỉ quay lui **code**. Nếu bản mới đã sửa cấu trúc bảng thì bản cũ có thể không chạy được nữa. Hai thói quen giúp bạn an toàn:

- **Sao lưu ngay trước khi cập nhật.**
- Thay đổi bảng theo kiểu **chỉ thêm, chưa xóa**: thêm cột mới trước, vài phiên bản sau mới xóa cột cũ. Nhờ vậy bản cũ và bản mới cùng chạy được trên một database.

---

## 6. Sao lưu tự động

File `backup.sh`, giữ lại 7 bản gần nhất:

```bash
#!/bin/bash
set -e
cd "$(dirname "$0")"
source .env
mkdir -p backup
FILE=backup/pho-$(date +%Y%m%d-%H%M%S).sql.gz

docker compose exec -T -e MYSQL_PWD="$DB_PASSWORD" db \
    mysqldump -uapp --no-tablespaces pho | gzip > "$FILE"

ls -t backup/*.sql.gz | tail -n +8 | xargs -r rm      # chỉ giữ 7 bản mới nhất
echo "Da sao luu: $FILE"
```

```console
$ ./backup.sh
Da sao luu: backup/pho-20261223-181210.sql.gz
$ zcat backup/*.sql.gz | grep INSERT
INSERT INTO `feedback` VALUES (1,'Phở ngon, nước trong');
```

`MYSQL_PWD` đưa mật khẩu qua biến môi trường nên không hiện trên dòng lệnh. `-T` cần có khi chạy trong kịch bản, vì không có người ngồi gõ phím.

Cho máy tự chạy lúc 3 giờ sáng mỗi ngày: gõ `crontab -e` rồi thêm dòng:

```text
0 3 * * * /opt/pho-app/backup.sh >> /opt/pho-app/backup.log 2>&1
```

> [!WARNING]
> Bản sao lưu nằm **cùng máy** với database thì máy hỏng là mất cả hai. Hãy chép thêm ra nơi khác, và thỉnh thoảng thử khôi phục như ở [bài 4, mục 6](./04-volumes.md#6-sao-lưu-và-khôi-phục).

---

## 7. Để GitHub làm thay bạn

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Ý tưởng

Bạn gắn thẻ phiên bản cho code: `git tag 1.2.0` rồi `git push --tags`. GitHub thấy thẻ mới thì mượn một máy tạm, làm lại **đúng những bước bạn vừa làm bằng tay**: build, đẩy, rồi vào máy chủ chạy `deploy.sh`.

### 7.2. File quy trình

Tạo file `.github/workflows/release.yml` trong dự án:

```yaml
name: release

on:
  push:
    tags: ["*.*.*"]                 # chỉ chạy khi có thẻ dạng 1.2.0

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Lấy mã nguồn
        uses: actions/checkout@v6

      - name: Đăng nhập Docker Hub
        uses: docker/login-action@v4
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Chuẩn bị công cụ build
        uses: docker/setup-buildx-action@v4

      - name: Build và đẩy image
        uses: docker/build-push-action@v7
        with:
          context: ./api
          push: true
          tags: ${{ vars.DOCKERHUB_USERNAME }}/pho-api:${{ github.ref_name }}

  deploy:
    needs: build                    # build xong mới được chạy
    runs-on: ubuntu-latest
    steps:
      - name: Cập nhật máy chủ
        env:
          SSH_KEY: ${{ secrets.SERVER_SSH_KEY }}
          KNOWN_HOSTS: ${{ secrets.SERVER_KNOWN_HOSTS }}
          HOST: ${{ vars.SERVER_HOST }}
          VERSION: ${{ github.ref_name }}
        run: |
          mkdir -p ~/.ssh && chmod 700 ~/.ssh
          echo "$KNOWN_HOSTS" > ~/.ssh/known_hosts
          echo "$SSH_KEY" > ~/.ssh/id && chmod 600 ~/.ssh/id
          ssh -i ~/.ssh/id "deploy@$HOST" "cd /opt/pho-app && ./deploy.sh $VERSION"
```

| Phần | Nghĩa |
| :--- | :--- |
| `on: push: tags` | Khi nào thì chạy |
| `jobs` | Các việc lớn. `deploy` có `needs: build` nên phải chờ |
| `uses: ...@v4` | Dùng lại một bước người khác viết sẵn, có ghi phiên bản |
| `${{ github.ref_name }}` | Tên thẻ vừa đẩy, ví dụ `1.2.0`, dùng luôn làm tag của image |
| `${{ secrets.... }}` | Giá trị bí mật, cất trong phần cài đặt của kho code |

`deploy.sh` trả về lỗi khi phải quay lui, nên GitHub cũng hiện dấu đỏ và gửi email cho bạn. Bạn biết ngay bản mới có vấn đề, trong khi khách vẫn dùng bản cũ.

### 7.3. Cất bí mật ở đâu?

Vào kho code trên GitHub: **Settings**, **Secrets and variables**, **Actions**.

- `DOCKERHUB_TOKEN`: tạo trong phần cài đặt tài khoản Docker Hub. Dùng **token**, không dùng mật khẩu thật, vì token giới hạn được quyền và hủy được bất cứ lúc nào.
- `SERVER_SSH_KEY`: một khóa SSH **riêng cho việc triển khai**, không dùng khóa cá nhân của bạn.
- `SERVER_KNOWN_HOSTS`: kết quả của lệnh `ssh-keyscan dia-chi-may-chu`, chạy một lần từ máy bạn. Nhờ nó, máy của GitHub biết chắc đang nói chuyện với đúng máy chủ.

> [!CAUTION]
> Đừng bao giờ viết thẳng mật khẩu hay token vào file `.yml`. File này nằm trong Git, ai xem được kho code là thấy.

### 7.4. CI trước, CD sau

Mới bắt đầu thì chỉ cần job `build`: mỗi lần có thẻ mới, image tự được build và đẩy lên kho. Còn cập nhật máy chủ thì bạn vào chạy `./deploy.sh 1.2.0` bằng tay. Quen rồi hãy thêm job `deploy`. Nên thêm cả bước **chạy test** trước khi build, để code hỏng không bao giờ thành image.

---

## 8. Sau Docker thì học gì?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Docker Compose chạy tốt trên **một máy**. Khi một máy không đủ, hoặc không được phép ngừng dù một máy hỏng, người ta dùng **công cụ điều phối** (orchestrator): quản lý container trên **nhiều máy** như thể một máy.

| | Docker Compose | Docker Swarm | Kubernetes |
| :--- | :--- | :--- | :--- |
| Số máy | Một | Nhiều | Nhiều |
| Tự thay container bị bệnh | Không | Có | Có (có cách kiểm tra riêng) |
| Cập nhật không gián đoạn | Không có sẵn | Có | Có |
| Độ khó | Dễ | Vừa | Khó |
| Hợp với | Đồ án, công ty nhỏ, một máy chủ | Hệ thống vừa, muốn đơn giản | Hệ thống lớn, phổ biến nhất trong tuyển dụng |

**Đừng vội học Kubernetes.** Mọi khái niệm của nó (image, cổng, volume, healthcheck, giới hạn RAM) đều xây trên những gì bạn vừa học. Chắc Docker rồi thì học nó nhanh hơn nhiều.

Thứ tự gợi ý: Linux cơ bản, Docker, CI/CD, một nhà cung cấp cloud, rồi mới tới Kubernetes.

---

## 9. Đoán kết quả

### 9.1. Quay lui được không?

Nhóm bạn luôn đẩy image với tag `latest`. Bản mới lỗi. Quay lui thế nào?

<details>
<summary><b>Xem đáp án</b></summary>

Rất khó. Tag `latest` đã trỏ sang bản lỗi, còn bản cũ không có tên để gọi. Phải tìm lại đúng commit cũ rồi build lại trong lúc khách đang chờ. Vì vậy phải đánh số phiên bản.

</details>

### 9.2. Cổng có mở không?

Máy chủ Ubuntu bật `ufw`, chỉ cho phép cổng 22 và 80. Compose có `db` với `ports: "3306:3306"`. Từ Internet có nối tới MySQL được không?

<details>
<summary><b>Xem đáp án</b></summary>

Có. Cổng do Docker mở không đi qua luật của `ufw`. Phải bỏ `ports`, hoặc viết `127.0.0.1:3306:3306`.

</details>

### 9.3. Sửa thẳng trên máy chủ

Có lỗi gấp, một bạn vào máy chủ, `docker exec` vào container sửa file cho chạy được, rồi đi về. Tuần sau phát hành bản mới. Chuyện gì xảy ra?

<details>
<summary><b>Xem đáp án</b></summary>

Phần sửa biến mất vì container mới tạo từ image mới, lỗi cũ quay lại, và không ai nhớ đã sửa gì. Mọi thay đổi phải đi qua code, build thành image có phiên bản mới.

</details>

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Chỉ dùng tag `latest` | Không biết đang chạy bản nào, không quay lui được |
| 2 | Chép mã nguồn lên máy chủ rồi build ở đó | Tốn tài nguyên máy chủ, mỗi lần build có thể khác. Build một chỗ, chạy mọi nơi |
| 3 | Đẩy `.env` hoặc khóa SSH lên Git | Phải đổi hết mật khẩu và khóa ngay |
| 4 | Tin rằng `ufw` che được cổng của Docker | Bỏ `ports` không cần thiết |
| 5 | Cập nhật mà không dùng `--wait` | Lệnh báo xong nhưng ứng dụng đang chết |
| 6 | Lỗi ở máy chủ thì ngồi sửa ngay tại chỗ | Quay lui trước, tìm lỗi sau |
| 7 | Cập nhật database kiểu xóa cột ngay | Không quay lui được code |
| 8 | Sao lưu để cùng máy | Máy hỏng là mất cả hai |
| 9 | `exec format error` trên máy chủ | Image build cho loại chip khác. Thêm `--platform linux/amd64` |
| 10 | `pull access denied` | Kho riêng tư mà máy chủ chưa `docker login`, hoặc sai tên image |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Code tới máy chủ dưới dạng **image**, không phải mã nguồn. Build một lần, chạy mọi nơi.
> - Mỗi bản phát hành một **tag riêng**, không ghi đè, không dựa vào `latest`.
> - Máy chủ chỉ cần `compose.yaml`, `.env` và Docker.
> - Cập nhật: tải image mới, đổi `TAG`, `up -d --wait`. Lỗi thì đổi `TAG` về bản cũ.
> - **Quay lui trước, tìm lỗi sau.** Sao lưu database trước mỗi lần cập nhật.
> - `ufw` không che được cổng của container.
> - CI/CD chỉ là máy làm lại đúng những bước bạn đã làm bằng tay.

**Trả lời phỏng vấn trong 30 giây:** *"Mỗi khi em gắn thẻ phiên bản, GitHub Actions build image, đẩy lên Docker Hub với tag đúng số phiên bản đó, rồi gọi máy chủ cập nhật. Máy chủ chạy docker compose up với --wait, dựa vào healthcheck. Nếu bản mới không khỏe thì kịch bản tự đổi về tag cũ. Mật khẩu em để trong secrets của GitHub và file .env trên máy chủ, không nằm trong image hay Git."*

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** dùng máy ảo Ubuntu làm máy chủ. Chưa có tài khoản Docker Hub thì build image ngay trên máy ảo để tập phần cập nhật và quay lui.

### 12.1. Dễ: Đọc số phiên bản

Ứng dụng đang ở `2.3.1`. Bản tiếp theo nên đánh số mấy trong từng trường hợp?

1. Sửa lỗi chính tả trên trang chủ.
2. Thêm tính năng tìm kiếm góp ý.
3. Đổi đường dẫn `/api/feedback` thành `/api/reviews`, đường cũ bị xóa.

<details>
<summary><b>Gợi ý</b></summary>

Nhớ thứ tự **lớn.nhỏ.vá**. Thay đổi nào làm người đang dùng cách cũ bị hỏng?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `2.3.2`: chỉ là vá lỗi.
2. `2.4.0`: thêm tính năng, cách dùng cũ vẫn chạy. Số vá về 0.
3. `3.0.0`: ai đang gọi `/api/feedback` sẽ bị hỏng.

</details>

### 12.2. Vừa: Biết đang chạy bản nào

Chỉ dùng lệnh Docker trên máy chủ (không xem `.env`), hãy tìm xem `api` đang chạy phiên bản nào, và được tạo lúc nào.

<details>
<summary><b>Gợi ý</b></summary>

`docker compose ps` có cột `IMAGE`. Thời điểm tạo thì `docker inspect` có.

</details>

<details>
<summary><b>Lời giải</b></summary>

```console
$ docker compose ps api --format "{{.Image}}"
an2005/pho-api:1.2
$ docker compose images api
CONTAINER           REPOSITORY          TAG                 PLATFORM            IMAGE ID            SIZE                CREATED
pho-api-1           an2005/pho-api      1.2                 linux/amd64         061fd9a76841        782MB               About a minute ago
$ docker inspect -f "{{.Created}}" pho-api-1
2026-12-23T11:12:13.913991575Z
```

Ngoài đời, nhiều ứng dụng còn in số phiên bản ra log lúc khởi động, hoặc có địa chỉ `/version`, để ai cũng kiểm tra được mà không cần vào máy chủ.

</details>

### 12.3. Khó: Sao lưu trước khi cập nhật

Sửa `deploy.sh` để **luôn** chạy `backup.sh` trước khi đổi phiên bản, và **không cập nhật** nếu sao lưu thất bại. Kiểm chứng bằng cách tắt `db` rồi thử triển khai.

<details>
<summary><b>Gợi ý</b></summary>

`set -e` làm kịch bản dừng ngay khi một lệnh thất bại. Nhưng trong `backup.sh` có dấu `|`: mặc định chỉ lệnh **cuối cùng** của chuỗi được xét. Tìm hiểu `set -o pipefail`.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `backup.sh`, đổi dòng `set -e` thành:

```bash
set -eo pipefail
```

Trong `deploy.sh`, thêm **trước** dòng `set_tag "$NEW"`:

```bash
./backup.sh
```

Tắt `db` rồi thử:

```console
$ ./deploy.sh 1.0
Image an2005/pho-api:1.0 Pulled
Image mysql:8.4 Pulled
Image an2005/pho-web:1.0 Pulled
service "db" is not running
```
```console
$ grep TAG .env
TAG=1.2
```

Sao lưu thất bại nên kịch bản dừng ngay, `TAG` vẫn là bản cũ, không có gì bị thay đổi. Thiếu `pipefail` thì `gzip` vẫn "thành công" với một file rỗng, và bạn sẽ yên tâm với một bản sao lưu không có gì bên trong. Đó là loại lỗi nguy hiểm nhất.

</details>

---

## 13. Câu hỏi ôn tập

### Phát hành

<details>
<summary><b>Câu 1:</b> Kể bốn chặng từ code tới máy chủ.</summary>

Đẩy code lên GitHub, build image, đẩy image lên registry, máy chủ tải về và chạy.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao máy chủ không cần mã nguồn và JDK?</summary>

Nó chỉ tải image đã build sẵn về chạy, trong image có đủ mọi thứ.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao không nên build lại image trên máy chủ?</summary>

Tốn tài nguyên, và bản build lại có thể khác bản đã kiểm tra.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao chỉ dùng tag <code>latest</code> thì khó quay lui?</summary>

Tag đó đã trỏ sang bản mới, bản cũ không còn tên để gọi lại.

</details>

<details>
<summary><b>Câu 5:</b> Trong số phiên bản <code>2.3.1</code>, ba số nghĩa là gì?</summary>

Lớn, nhỏ, vá. Tăng số lớn khi cách dùng cũ bị hỏng, số nhỏ khi thêm tính năng, số vá khi sửa lỗi.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao không được ghi đè một tag đã phát hành?</summary>

Cùng một tên mà nội dung khác nhau thì không còn biết đang chạy gì, và quay lui mất ý nghĩa.

</details>

<details>
<summary><b>Câu 7:</b> Lỗi <code>exec format error</code> khi chạy image trên máy chủ do đâu?</summary>

Image build cho loại chip khác. Build lại với `--platform linux/amd64`.

</details>

### Máy chủ

<details>
<summary><b>Câu 8:</b> Trên máy chủ cần những file nào để chạy dự án trong bài?</summary>

`compose.yaml`, `.env` và `db/init.sql`. Không cần mã nguồn, JDK hay Maven. Riêng `.env` thì tạo tay trên máy chủ, không tải lên Git.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao <code>ufw</code> không chặn được cổng mở bằng <code>ports</code> của Docker?</summary>

Docker chuyển gói tin đi trước khi luật của `ufw` được xét. Vì vậy `ufw status` nhìn rất an toàn mà database vẫn mở ra Internet. Cách chắc chắn là không khai báo `ports` cho nó.

</details>

<details>
<summary><b>Câu 10:</b> Muốn giấu database trên máy chủ thì làm thế nào?</summary>

Không khai báo `ports` cho nó, hoặc chỉ gắn với `127.0.0.1`.

</details>

<details>
<summary><b>Câu 11:</b> Muốn xem database trên máy chủ từ nhà một cách an toàn thì làm sao?</summary>

Gắn cổng với `127.0.0.1` trên máy chủ, rồi nối qua đường hầm SSH.

</details>

<details>
<summary><b>Câu 12:</b> Caddy giúp gì khi đặt ở cửa hệ thống?</summary>

Làm reverse proxy, tự xin và gia hạn chứng chỉ HTTPS. File cấu hình chỉ vài dòng: tên miền và `reverse_proxy api:8080`. Điều kiện là tên miền đã trỏ về máy chủ, và cổng 80, 443 đang mở.

</details>

### Cập nhật và quay lui

<details>
<summary><b>Câu 13:</b> Cập nhật lên bản mới gồm những bước nào?</summary>

Tải image mới bằng `docker compose pull`, đổi `TAG`, rồi `docker compose up -d --wait`.

</details>

<details>
<summary><b>Câu 14:</b> <code>--wait</code> có tác dụng gì?</summary>

Lệnh chỉ kết thúc khi các service đã khỏe, và trả về lỗi nếu có service không khỏe.

</details>

<details>
<summary><b>Câu 15:</b> Bản mới bị lỗi trên máy chủ, việc đầu tiên cần làm là gì?</summary>

Quay lui về bản cũ cho khách dùng được, rồi mới tìm lỗi. Đổi `TAG` về số cũ rồi `docker compose up -d` chỉ mất vài giây. Ngồi sửa trên máy chủ trong lúc khách đang bị lỗi là cách làm tệ nhất.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao kịch bản triển khai cần healthcheck?</summary>

Để biết tự động rằng bản mới có thật sự phục vụ được không. Không có nó, `up -d` báo thành công ngay khi container vừa bật, dù ứng dụng chết sau đó ba giây.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao quay lui code dễ mà quay lui database khó?</summary>

Dữ liệu và cấu trúc bảng đã thay đổi. Bản code cũ có thể không hiểu cấu trúc mới.

</details>

<details>
<summary><b>Câu 18:</b> Thay đổi bảng thế nào để vẫn quay lui được code?</summary>

Chỉ thêm cột mới trước, chưa xóa cột cũ, vài phiên bản sau mới dọn.

</details>

<details>
<summary><b>Câu 19:</b> Cập nhật bằng Compose có gián đoạn không?</summary>

Có vài giây, vì container cũ bị thay bằng container mới. Muốn không gián đoạn thì cần ít nhất hai bản chạy cùng lúc và thay từng bản một, hoặc dùng Kubernetes.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao không nên sửa file trực tiếp trong container trên máy chủ?</summary>

Lần cập nhật sau là mất phần sửa, và không ai biết đã thay đổi gì.

</details>

### Sao lưu

<details>
<summary><b>Câu 21:</b> Vì sao nên sao lưu ngay trước khi cập nhật?</summary>

Để còn đường quay lại nếu bản mới làm hỏng dữ liệu. Quay lui code thì dễ, còn cột đã xóa hay dữ liệu đã đổi thì chỉ có bản sao lưu cứu được.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao không để bản sao lưu cùng máy với database?</summary>

Máy hỏng là mất cả dữ liệu lẫn bản sao lưu. Nên giữ ít nhất một bản ở nơi khác: máy khác, hoặc dịch vụ lưu trữ như S3, Google Drive.

</details>

<details>
<summary><b>Câu 23:</b> <code>set -o pipefail</code> quan trọng thế nào trong kịch bản sao lưu?</summary>

Không có nó, `mysqldump` thất bại mà `gzip` vẫn báo thành công với file rỗng.

</details>

### CI/CD và học tiếp

<details>
<summary><b>Câu 24:</b> CI là gì?</summary>

Mỗi lần đẩy code, máy tự build và kiểm tra. Viết tắt của Continuous Integration. Nhờ vậy lỗi lộ ra sau vài phút, không phải tới hôm nộp bài.

</details>

<details>
<summary><b>Câu 25:</b> CD là gì?</summary>

Tự đưa bản đã qua kiểm tra lên máy chủ. Viết tắt của Continuous Delivery hoặc Deployment. Delivery thì còn một người bấm nút, Deployment thì tự động hoàn toàn.

</details>

<details>
<summary><b>Câu 26:</b> Mật khẩu Docker Hub cho GitHub Actions nên cất ở đâu, dạng nào?</summary>

Trong phần Secrets của kho code, và dùng token thay cho mật khẩu thật.

</details>

<details>
<summary><b>Câu 27:</b> Job <code>deploy</code> có <code>needs: build</code> nghĩa là gì?</summary>

Chỉ chạy sau khi job `build` thành công. Không có dòng này thì hai job chạy song song, và máy chủ có thể tải về bản cũ vì bản mới chưa build xong.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao nên dùng khóa SSH riêng cho việc triển khai?</summary>

Lộ thì chỉ cần hủy khóa đó, không ảnh hưởng tài khoản cá nhân.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào Docker Compose không còn đủ?</summary>

Khi cần nhiều máy, cần cập nhật không gián đoạn, hoặc không được ngừng dù một máy hỏng.

</details>

<details>
<summary><b>Câu 30:</b> Kubernetes hơn Compose ở những điểm nào?</summary>

Chạy trên nhiều máy, tự thay container bị bệnh, cập nhật không gián đoạn. Đổi lại khó học hơn nhiều.

</details>

---

| [« Bài 8: Vận hành và tìm lỗi](./08-production-and-troubleshooting.md) | [Về đầu trang](#bài-9-đưa-lên-máy-chủ-và-tự-động-hóa-deployment-and-cicd) | [Phần Spring Boot »](../../spring-boot/basics/01-overview.md) |
| :--- | :---: | ---: |
