# Bài 11: Dữ liệu cực nhanh với Redis

> **Spring Boot · Data · Bài 11/13**
>
> MySQL giữ dữ liệu trên đĩa, chắc chắn nhưng phải đi một vòng. **Redis** giữ dữ liệu trong bộ nhớ, trả lời dưới một phần nghìn giây. Nó không thay MySQL, mà đứng bên cạnh lo những việc MySQL làm chậm hoặc làm không tiện: nhớ tạm kết quả, mã OTP tự hết hạn, đếm lượt gọi, bảng xếp hạng.

**Sau bài này bạn sẽ nắm được:**

- [x] Đọc ghi Redis từ Spring Boot, đặt thời gian sống cho dữ liệu
- [x] Chọn đúng kiểu dữ liệu: String, Hash, List, Set, Sorted Set
- [x] Dùng Redis làm cache chung cho nhiều máy chủ với `@Cacheable`
- [x] Viết OTP, giới hạn số lần gọi, bảng xếp hạng
- [x] Biết Redis **không** hợp với việc gì

**Bản đồ bài học:**

```mermaid
mindmap
  root((Redis))
    Vì sao nhanh
      Trong bộ nhớ
      Khóa và giá trị
    Năm kiểu
      String
      Hash
      List
      Set
      Sorted Set
    Công dụng
      Cache
      OTP có hạn
      Giới hạn lượt gọi
      Xếp hạng
      Khóa phân tán
    Cẩn thận
      Hết bộ nhớ
      Mất khi tắt
      Cache cũ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở `redis-cli` ở một cửa sổ, ứng dụng ở cửa sổ kia. Ứng dụng ghi gì, gõ `GET` xem liền.
> 2. Khi dạy, đi từ **bài toán** ("mã OTP phải tự biến mất sau 5 phút") rồi mới tới kiểu dữ liệu.
> 3. Với mỗi khóa bạn tạo, trả lời ba câu: tên khóa là gì, sống bao lâu, mất thì sao?

> [!NOTE]
> **Kiến thức cần có trước:** [Cache căn bản](../advanced/08-caching-async-and-scheduling.md), [Docker](../../devops/docker/02-containers.md) để chạy Redis cho nhanh. Muốn hiểu chính Redis (dòng lệnh, Lua, lưu xuống đĩa, đầy bộ nhớ) thì đọc [bài Redis của phần Database](../../database/nosql/02-redis.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-data-redis`. Chạy Redis bằng `docker run -d -p 6379:6379 redis:8`. Không cần cấu hình gì thêm, mặc định ứng dụng kết nối `localhost:6379`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Các lệnh chạy thật với máy chủ Redis, dùng thư viện kết nối Jedis thay cho Lettuce mặc định. Code trong bài giống hệt nhau ở cả hai.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Đọc ghi đầu tiên](#1-đọc-ghi-đầu-tiên)
2. [Năm kiểu dữ liệu, năm bài toán](#2-năm-kiểu-dữ-liệu-năm-bài-toán)
3. [Cache dùng chung cho nhiều máy chủ](#3-cache-dùng-chung-cho-nhiều-máy-chủ)
4. [Ba bài toán thực tế](#4-ba-bài-toán-thực-tế)
5. [Khi Redis chết thì sao?](#5-khi-redis-chết-thì-sao)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp](#8-ví-dụ-tổng-hợp)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán của An có **kho lạnh** ở tầng hầm và một cái **bàn nhỏ** cạnh quầy.

Kho lạnh chứa mọi thứ, có sổ sách, khóa cẩn thận. Mất điện cũng không mất gì. Nhưng mỗi lần xuống lấy là hai phút.

Bàn nhỏ thì ở ngay tầm tay. An để lên đó vài thứ **hay dùng nhất**: ống hút, đường, ly. Bàn không rộng, nên có quy tắc: đồ nào đặt lên cũng dán giấy ghi **giờ bỏ đi**. Quá giờ thì dọn.

An còn dùng bàn đó để ghi mấy thứ **tạm bợ**: "Bàn 5 đọc số 4821 để nhận nước", ghi trên miếng giấy, năm phút sau vứt. Không ai mang mấy con số đó xuống kho.

Tối dọn quán, có hôm nhân viên lau sạch bàn. Không sao cả. Mọi thứ quan trọng đều ở dưới kho. Chỉ là sáng hôm sau, vài ly đầu tiên phải chờ lâu hơn một chút.

![Kho lạnh dưới tầng hầm và cái bàn nhỏ cạnh quầy, mỗi món trên bàn có dán giờ bỏ đi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/11-story.png)

Đối chiếu sang phần mềm:

- Kho lạnh là **MySQL**. Bàn nhỏ là **Redis**.
- Giấy ghi giờ bỏ đi là **TTL** (thời gian sống).
- Ống hút, đường để sẵn là **cache**. Số nhận nước là **OTP**.
- Lau sạch bàn là Redis bị khởi động lại. Thiết kế tốt thì hệ thống **chậm đi chứ không hỏng**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Redis** | Kho khóa và giá trị nằm trong bộ nhớ | Bàn nhỏ cạnh quầy |
| **Key** | Tên để tìm lại giá trị | Nhãn trên miếng giấy |
| **TTL** | Thời gian sống, hết là tự mất | Giờ bỏ đi |
| **Sorted Set** | Tập hợp luôn xếp theo điểm | Bảng xếp hạng dán tường |
| **Eviction** | Redis tự bỏ bớt khi đầy bộ nhớ | Bàn chật thì dẹp món ít dùng |
| **Cache stampede** | Cache vừa hết hạn, hàng nghìn request cùng đổ vào database | Hết ống hút, mười người cùng chạy xuống kho |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Đọc ghi Redis, chọn kiểu dữ liệu, dùng làm cache |
| **Lần hai** | 4, 5 | Viết OTP, giới hạn lượt gọi, bảng xếp hạng |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về khóa phân tán, mất dữ liệu, eviction |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Đọc ghi đầu tiên

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.ValueOperations;

import java.time.Duration;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) throws Exception {
        StringRedisTemplate redis = SpringApplication.run(DemoApplication.class, args).getBean(StringRedisTemplate.class);
        ValueOperations<String, String> values = redis.opsForValue();

        values.set("greeting", "Xin chào Redis");
        System.out.println(values.get("greeting"));
        System.out.println("khóa không có: " + values.get("khong-co"));

        values.set("otp:0901", "4821", Duration.ofSeconds(1));               // tự mất sau 1 giây
        System.out.println("OTP lúc mới tạo: " + values.get("otp:0901"));
        Thread.sleep(1200);
        System.out.println("OTP sau 1,2 giây: " + values.get("otp:0901"));

        System.out.println("đếm: " + values.increment("views:101") + ", " + values.increment("views:101"));
        System.out.println("xóa: " + redis.delete("greeting"));
    }
}
```

**Kết quả:**

```text
Xin chào Redis
khóa không có: null
OTP lúc mới tạo: 4821
OTP sau 1,2 giây: null
đếm: 1, 2
xóa: true
```

- `StringRedisTemplate` có sẵn, chỉ việc tiêm vào.
- `opsForValue()` là nhóm lệnh cho kiểu đơn giản nhất.
- `increment` an toàn khi nghìn người cùng gọi: Redis chạy **từng lệnh một**, không có chuyện hai người cùng cộng rồi mất một.

**Đặt tên khóa** theo dạng `loại:định-danh`, ví dụ `otp:0901`, `cart:42`. Redis không có bảng, tên khóa chính là cách bạn sắp xếp.

---

## 2. Năm kiểu dữ liệu, năm bài toán

![Năm kiểu dữ liệu của Redis và công dụng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/11-types.png)

| Kiểu | Giống trong Java | Dùng cho | Nhóm lệnh |
| :--- | :--- | :--- | :--- |
| **String** | `String`, `int` | Cache, OTP, bộ đếm | `opsForValue()` |
| **Hash** | `Map<String, String>` | Giỏ hàng, hồ sơ | `opsForHash()` |
| **List** | `Deque` | Hàng đợi đơn giản, "10 mục gần nhất" | `opsForList()` |
| **Set** | `Set` | Người đã thích, chống trùng | `opsForSet()` |
| **Sorted Set** | `TreeMap` theo điểm | Bảng xếp hạng | `opsForZSet()` |

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.data.redis.core.StringRedisTemplate;

import java.util.List;
import java.util.TreeMap;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        StringRedisTemplate redis = SpringApplication.run(DemoApplication.class, args).getBean(StringRedisTemplate.class);

        // Hash: giỏ hàng của khách 42
        redis.opsForHash().increment("cart:42", "tra-sua", 2);
        redis.opsForHash().increment("cart:42", "tra-sua", 1);
        redis.opsForHash().increment("cart:42", "banh", 1);
        System.out.println("giỏ hàng : " + new TreeMap<>(redis.opsForHash().entries("cart:42")));

        // List: 3 món vừa xem gần nhất
        for (String item : List.of("m1", "m2", "m3", "m4")) {
            redis.opsForList().leftPush("recent:42", item);
            redis.opsForList().trim("recent:42", 0, 2);
        }
        System.out.println("vừa xem  : " + redis.opsForList().range("recent:42", 0, -1));

        // Set: mỗi người chỉ thích được một lần
        redis.opsForSet().add("likes:post:7", "an", "chi");
        System.out.println("An thích lần nữa, thêm được: " + redis.opsForSet().add("likes:post:7", "an"));
        System.out.println("số lượt thích: " + redis.opsForSet().size("likes:post:7"));

        // Sorted Set: bảng xếp hạng
        redis.opsForZSet().incrementScore("rank", "an", 50);
        redis.opsForZSet().incrementScore("rank", "chi", 80);
        redis.opsForZSet().incrementScore("rank", "an", 40);
        System.out.println("hạng cao nhất: " + redis.opsForZSet().reverseRange("rank", 0, 0));
        System.out.println("hạng của chi (đếm từ 0): " + redis.opsForZSet().reverseRank("rank", "chi"));
    }
}
```

**Kết quả:**

```text
giỏ hàng : {banh=1, tra-sua=3}
vừa xem  : [m4, m3, m2]
An thích lần nữa, thêm được: 0
số lượt thích: 2
hạng cao nhất: [an]
hạng của chi (đếm từ 0): 1
```

Thử nghĩ làm bảng xếp hạng một triệu người bằng SQL: mỗi lần hỏi "tôi hạng mấy" phải đếm bao nhiêu người điểm cao hơn. Sorted Set trả lời gần như tức thì, dù có bao nhiêu người.

---

## 3. Cache dùng chung cho nhiều máy chủ

Cache trong bộ nhớ của Spring nằm riêng ở **từng** máy. Chạy ba máy là ba bản cache, có thể lệch nhau. Chuyển sang Redis thì cả ba nhìn vào **một** chỗ. Phần code `@Cacheable` không đổi, chỉ thêm `spring-boot-starter-cache` và cấu hình (dự án không phải web thì thêm cả `spring-boot-starter-jackson` để có JSON):

```properties
# application.properties
spring.cache.type=redis
spring.cache.redis.time-to-live=10m
spring.cache.redis.key-prefix=shop:
```

```java
// ProductView.java
package com.example.demo;

public record ProductView(Long id, String name, int price) { }
```

```java
// CacheConfig.java
package com.example.demo;

import org.springframework.boot.cache.autoconfigure.RedisCacheManagerBuilderCustomizer;
import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.cache.RedisCacheConfiguration;
import org.springframework.data.redis.serializer.JacksonJsonRedisSerializer;
import org.springframework.data.redis.serializer.RedisSerializationContext;
import org.springframework.data.redis.serializer.RedisSerializer;

import java.time.Duration;

@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    RedisCacheManagerBuilderCustomizer jsonCache() {
        RedisSerializer<ProductView> json = new JacksonJsonRedisSerializer<>(ProductView.class);
        return builder -> builder.withCacheConfiguration("products",
                RedisCacheConfiguration.defaultCacheConfig()
                        .entryTtl(Duration.ofMinutes(10))
                        .prefixCacheNameWith("shop:")
                        .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(json)));
    }
}
```

```java
// ProductService.java
package com.example.demo;

import org.springframework.cache.annotation.CacheEvict;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@Service
public class ProductService {

    private final Map<Long, ProductView> database = new ConcurrentHashMap<>(Map.of(1L, new ProductView(1L, "Trà sữa", 30_000)));

    @Cacheable("products")
    public ProductView find(Long id) {
        System.out.println("  hỏi database về món " + id);
        return database.get(id);
    }

    @CacheEvict(cacheNames = "products", key = "#id")
    public void changePrice(Long id, int price) {
        database.computeIfPresent(id, (key, old) -> new ProductView(id, old.name(), price));
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.data.redis.core.StringRedisTemplate;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        ProductService products = context.getBean(ProductService.class);
        System.out.println(products.find(1L));
        System.out.println(products.find(1L));
        products.changePrice(1L, 35_000);
        System.out.println(products.find(1L));

        StringRedisTemplate redis = context.getBean(StringRedisTemplate.class);
        System.out.println("trong Redis: " + redis.keys("shop:*") + " = " + redis.opsForValue().get("shop:products::1"));
    }
}
```

**Kết quả:**

```text
  hỏi database về món 1
ProductView[id=1, name=Trà sữa, price=30000]
ProductView[id=1, name=Trà sữa, price=30000]
  hỏi database về món 1
ProductView[id=1, name=Trà sữa, price=35000]
trong Redis: [shop:products::1] = {"id":1,"name":"Trà sữa","price":35000}
```

Ba quyết định quan trọng trong cấu hình:

- **TTL**: luôn đặt. Quên xóa cache ở đâu đó thì tệ nhất cũng chỉ sai 10 phút.
- **JSON** thay cho kiểu nhị phân mặc định của Java: đọc được bằng mắt, và thêm một trường vào `record` không làm hỏng dữ liệu cũ.
- **Tiền tố khóa**: nhiều ứng dụng dùng chung một Redis thì không giẫm lên nhau.

> [!WARNING]
> Ứng dụng khác sửa thẳng vào database thì cache không biết. Mọi chỗ sửa dữ liệu phải đi qua service có `@CacheEvict`, và TTL là lưới đỡ cuối cùng.

---

## 4. Ba bài toán thực tế

### 4.1. Mã OTP

Yêu cầu: hết hạn sau 5 phút, dùng **một lần**, sai quá 3 lần thì khóa.

```java
// OtpService.java
package com.example.demo;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

import java.security.SecureRandom;
import java.time.Duration;

@Service
public class OtpService {

    private static final Duration LIFETIME = Duration.ofMinutes(5);
    private static final int MAX_WRONG = 3;

    private final StringRedisTemplate redis;
    private final SecureRandom random = new SecureRandom();

    public OtpService(StringRedisTemplate redis) { this.redis = redis; }

    public String issue(String phone) {
        String code = "%06d".formatted(random.nextInt(1_000_000));
        redis.opsForValue().set("otp:" + phone, code, LIFETIME);
        redis.delete("otp:wrong:" + phone);
        return code;
    }

    public boolean verify(String phone, String input) {
        String key = "otp:" + phone;
        String wrongKey = "otp:wrong:" + phone;
        String expected = redis.opsForValue().get(key);
        if (expected == null) {
            return false;                                       // chưa xin mã, hết hạn, hoặc đã dùng
        }
        if (expected.equals(input)) {
            return Boolean.TRUE.equals(redis.delete(key));      // chỉ một người xóa được: dùng đúng một lần
        }
        Long wrong = redis.opsForValue().increment(wrongKey);
        redis.expire(wrongKey, LIFETIME);
        if (wrong >= MAX_WRONG) {
            redis.delete(key);                                  // hủy mã, phải xin lại
        }
        return false;
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        OtpService otp = SpringApplication.run(DemoApplication.class, args).getBean(OtpService.class);
        String code = otp.issue("0901");
        System.out.println("mã có 6 số: " + code.matches("\\d{6}"));
        System.out.println("đúng: " + otp.verify("0901", code));
        System.out.println("dùng lại: " + otp.verify("0901", code));

        String second = otp.issue("0902");
        for (int i = 0; i < 3; i++) otp.verify("0902", "sai");
        System.out.println("sai 3 lần rồi nhập đúng: " + otp.verify("0902", second));
    }
}
```

**Kết quả:**

```text
mã có 6 số: true
đúng: true
dùng lại: false
sai 3 lần rồi nhập đúng: false
```

Không có tác vụ dọn dẹp nào cả. TTL tự lo.

### 4.2. Giới hạn số lần gọi

Mỗi người tối đa 5 lần trong 10 giây. Ý tưởng: một bộ đếm cho mỗi **cửa sổ thời gian**, tự mất khi hết cửa sổ:

```java
// RateLimiter.java
package com.example.demo;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Component;

import java.time.Duration;

@Component
public class RateLimiter {

    private final StringRedisTemplate redis;

    public RateLimiter(StringRedisTemplate redis) { this.redis = redis; }

    public boolean allow(String user, int limit, Duration window) {
        long slot = System.currentTimeMillis() / window.toMillis();
        String key = "rate:" + user + ":" + slot;
        Long count = redis.opsForValue().increment(key);
        if (count == 1) {
            redis.expire(key, window.multipliedBy(2));
        }
        return count <= limit;
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

import java.time.Duration;
import java.util.ArrayList;
import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        RateLimiter limiter = SpringApplication.run(DemoApplication.class, args).getBean(RateLimiter.class);
        List<Boolean> an = new ArrayList<>();
        for (int i = 0; i < 7; i++) an.add(limiter.allow("an", 5, Duration.ofHours(1)));
        System.out.println("An gọi 7 lần: " + an);
        System.out.println("Chi gọi lần đầu: " + limiter.allow("chi", 5, Duration.ofHours(1)));
    }
}
```

**Kết quả:**

```text
An gọi 7 lần: [true, true, true, true, true, false, false]
Chi gọi lần đầu: true
```

Vì bộ đếm nằm ở Redis, chạy mười máy chủ vẫn đếm **chung** một con số. Đặt nó trong filter và trả về `429 Too Many Requests` là xong. Cách đếm này còn hở ở ranh giới giữa hai cửa sổ, và `increment` với `expire` là hai lệnh rời. Cách vá và các thuật toán khác có ở [bài Rate limiting](../../system-design/03-rate-limiting.md).

### 4.3. Chống cache stampede

Trang chủ có 5 000 người xem mỗi giây, dữ liệu cache vừa hết hạn: 5 000 request cùng thấy trống và cùng lao vào MySQL. Hai cách đơn giản:

- `@Cacheable(cacheNames = "home", sync = true)`: trong mỗi máy chủ chỉ **một** thread đi hỏi, các thread khác đợi.
- TTL **lệch nhau một chút**: 10 phút cộng ngẫu nhiên 0 tới 60 giây, để các khóa không hết hạn cùng lúc.

Số đo thật với 100 người cùng tới, và ba tai nạn khác của cache, có ở [bài Caching](../../system-design/02-caching.md#7-bốn-tai-nạn-của-cache).

---

## 5. Khi Redis chết thì sao?

Bàn bị lau sạch, quán vẫn phải bán được. Với cache, lỗi kết nối Redis mặc định làm **hỏng luôn** request. Đổi thành "coi như không có cache":

```java
@Configuration
public class CacheFallbackConfig implements CachingConfigurer {
    @Override
    public CacheErrorHandler errorHandler() {
        return new LoggingCacheErrorHandler();        // ghi log rồi đi tiếp, đọc thẳng từ database
    }
}
```

Nhớ đặt thời gian chờ ngắn, nếu không mỗi request lại đứng đợi Redis cả phút:

```properties
spring.data.redis.connect-timeout=500ms
spring.data.redis.timeout=500ms
```

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Redis có mất dữ liệu khi tắt không?

Có thể. Mặc định nó chụp ảnh xuống đĩa định kỳ, nên mất vài phút cuối. Bật chế độ ghi nhật ký (AOF) thì chỉ mất khoảng một giây. Dù vậy, quy tắc vẫn là: dữ liệu gốc nằm ở **MySQL**, Redis chỉ giữ thứ **tạo lại được** hoặc **mất cũng không sao**.

### 6.2. Đầy bộ nhớ thì sao?

Tùy `maxmemory-policy`. Dùng làm cache thì đặt `allkeys-lru`: tự bỏ những khóa lâu không ai dùng. Mặc định là `noeviction`: từ chối ghi, ứng dụng nhận lỗi.

### 6.3. Vì sao không nên dùng lệnh `KEYS`?

Redis chạy từng lệnh một. `KEYS *` trên một triệu khóa làm mọi người khác đứng đợi. Ví dụ ở mục 3 dùng cho dễ xem, còn dự án thật thì dùng `scan`.

### 6.4. Khóa phân tán

Hai máy chủ cùng chạy một tác vụ hẹn giờ, chỉ muốn một máy làm. Dùng `setIfAbsent`: ai đặt được thì làm:

```java
Boolean mine = redis.opsForValue().setIfAbsent("lock:daily-report", serverId, Duration.ofMinutes(10));
if (Boolean.TRUE.equals(mine)) { sendDailyReport(); }
```

Luôn kèm TTL, để máy giữ khóa có chết thì khóa vẫn tự nhả. Với việc liên quan tới tiền, đừng dựa vào khóa Redis một mình, hãy có thêm ràng buộc ở database. Xem [Race condition](../../system-design/01-race-condition.md).

### 6.5. Lettuce và Jedis

Hai thư viện kết nối. Spring Boot dùng **Lettuce** mặc định: một kết nối dùng chung cho nhiều thread. Jedis đơn giản hơn, mỗi thread mượn một kết nối từ pool. Code dùng `RedisTemplate` không đổi.

### 6.6. Lưu session trong Redis

Thêm `spring-boot-starter-session-data-redis`. Người dùng đăng nhập ở máy 1, request sau vào máy 2 vẫn nhận ra. Không phải sửa code.

---

## 7. Đoán kết quả

### 7.1. Khóa sống bao lâu?

```java
values.set("a", "1", Duration.ofMinutes(5));
values.set("a", "2");
```

<details>
<summary><b>Xem đáp án</b></summary>

**Mãi mãi.** Lệnh `set` thứ hai ghi đè cả giá trị lẫn TTL. Muốn giữ TTL cũ thì dùng `setIfPresent` cùng hạn mới, hoặc đặt lại hạn. Đây là nguyên nhân hay gặp khiến Redis đầy dần.

</details>

### 7.2. Có mấy câu hỏi database?

```java
@Cacheable("prices")
public Integer priceOf(String item) { return repository.findPrice(item); }   // món không tồn tại: trả về null
```

Gọi `priceOf("khong-co")` ba lần. Cache là Redis với cấu hình mặc định.

<details>
<summary><b>Xem đáp án</b></summary>

**Một.** Cache Redis của Spring lưu được cả `null`. Đây là điều tốt: chặn kiểu tấn công hỏi liên tục những mã không tồn tại để đánh vào database. Muốn không lưu `null` thì thêm `unless = "#result == null"`.

</details>

---

## 8. Ví dụ tổng hợp

Bảng xếp hạng cuộc thi có API: cộng điểm, xem top, xem hạng của mình.

```java
// Leaderboard.java
package com.example.demo;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.ZSetOperations;
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

@Service
public class Leaderboard {

    public record Entry(long position, String player, int score) { }

    private static final String KEY = "contest:2026:rank";
    private final ZSetOperations<String, String> ranks;

    public Leaderboard(StringRedisTemplate redis) { this.ranks = redis.opsForZSet(); }

    public int addScore(String player, int points) {
        return ranks.incrementScore(KEY, player, points).intValue();
    }

    public List<Entry> top(int size) {
        List<Entry> result = new ArrayList<>();
        for (var tuple : ranks.reverseRangeWithScores(KEY, 0, size - 1)) {
            result.add(new Entry(result.size() + 1, tuple.getValue(), tuple.getScore().intValue()));
        }
        return result;
    }

    public Optional<Entry> of(String player) {
        Long position = ranks.reverseRank(KEY, player);
        return position == null ? Optional.empty()
                : Optional.of(new Entry(position + 1, player, ranks.score(KEY, player).intValue()));
    }
}
```

```java
// LeaderboardController.java
package com.example.demo;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequestMapping("/contest")
public class LeaderboardController {

    private final Leaderboard leaderboard;
    public LeaderboardController(Leaderboard leaderboard) { this.leaderboard = leaderboard; }

    @PostMapping("/players/{player}/points/{points}")
    public int add(@PathVariable String player, @PathVariable int points) { return leaderboard.addScore(player, points); }

    @GetMapping("/top")
    public List<Leaderboard.Entry> top(@RequestParam(defaultValue = "10") int size) {
        return leaderboard.top(Math.clamp(size, 1, 100));
    }

    @GetMapping("/players/{player}")
    public ResponseEntity<Leaderboard.Entry> of(@PathVariable String player) {
        return ResponseEntity.of(leaderboard.of(player));
    }
}
```

```console
$ curl -X POST localhost:8080/contest/players/an/points/50
50
$ curl -X POST localhost:8080/contest/players/chi/points/80
80
$ curl -X POST localhost:8080/contest/players/lan/points/65
65
$ curl -X POST localhost:8080/contest/players/an/points/40
90
$ curl "localhost:8080/contest/top?size=2"
[{"position":1,"player":"an","score":90},{"position":2,"player":"chi","score":80}]
$ curl localhost:8080/contest/players/lan
{"position":3,"player":"lan","score":65}
$ redis-cli zrevrange contest:2026:rank 0 -1 withscores
an
90
chi
80
lan
65
```

Điểm gốc của từng lượt chơi vẫn nên ghi vào MySQL. Redis mất dữ liệu thì cộng lại từ MySQL là có bảng xếp hạng mới.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Unable to connect to Redis` | Redis chưa chạy, sai địa chỉ | `redis-cli ping` phải ra `PONG` |
| Đọc bằng `redis-cli` thấy chữ lạ `\xac\xed\x00` | Dùng bộ chuyển đổi mặc định của Java | `StringRedisTemplate`, hoặc JSON |
| `SerializationException` sau khi sửa class | Dữ liệu cache kiểu cũ | Dùng JSON, đổi tên cache khi đổi cấu trúc lớn |
| Redis đầy dần | Khóa không có TTL | Luôn đặt TTL, đặt `maxmemory-policy` |
| Sửa dữ liệu mà người dùng vẫn thấy cái cũ | Quên `@CacheEvict` | Xóa cache ở mọi chỗ ghi |
| `WRONGTYPE Operation against a key` | Dùng lệnh của kiểu này trên khóa của kiểu kia | Đặt tên khóa rõ ràng theo loại |
| Redis chết kéo theo cả trang web | Không có đường lui | `LoggingCacheErrorHandler` và timeout ngắn |

---

## 10. Tóm tắt nhanh

- Redis: khóa và giá trị, trong bộ nhớ, rất nhanh. **Không thay MySQL.**
- `StringRedisTemplate`: `opsForValue`, `opsForHash`, `opsForList`, `opsForSet`, `opsForZSet`.
- **Luôn đặt TTL.**
- Cache chung: `spring.cache.type=redis`, lưu JSON, có tiền tố khóa.
- OTP dùng TTL, giới hạn lượt gọi dùng `increment`, xếp hạng dùng Sorted Set.
- Thiết kế sao cho Redis mất sạch thì hệ thống chỉ **chậm**, không **hỏng**.
- Tránh `KEYS`, đặt timeout ngắn.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Chọn kiểu dữ liệu

1. Danh sách người đang trực tuyến, không trùng 2. 20 thông báo mới nhất 3. Số lượt xem của một video 4. Thông tin một phiên: tên, vai trò, ngôn ngữ 5. Top bài hát trong tuần

<details>
<summary><b>Xem đáp án</b></summary>

1. Set. 2. List kèm `trim`. 3. String với `increment`. 4. Hash. 5. Sorted Set.

</details>

### 11.2. Vừa: Chống bấm hai lần

Khách bấm "Đặt hàng" hai lần liên tiếp. Trình duyệt gửi kèm một mã `requestId`. Viết `firstTime(requestId)` chỉ trả về `true` cho lần đầu trong 10 phút. Gọi hai lần cùng mã, rồi một lần mã khác:

```text
true
false
true
```

<details>
<summary><b>Gợi ý</b></summary>

`setIfAbsent` trả về `true` khi khóa chưa có. Một lệnh duy nhất, không cần kiểm tra rồi mới đặt.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DuplicateGuard.java
package com.example.demo;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Component;

import java.time.Duration;

@Component
public class DuplicateGuard {
    private final StringRedisTemplate redis;
    public DuplicateGuard(StringRedisTemplate redis) { this.redis = redis; }

    public boolean firstTime(String requestId) {
        return Boolean.TRUE.equals(
                redis.opsForValue().setIfAbsent("request:" + requestId, "1", Duration.ofMinutes(10)));
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        DuplicateGuard guard = SpringApplication.run(DemoApplication.class, args).getBean(DuplicateGuard.class);
        System.out.println(guard.firstTime("abc"));
        System.out.println(guard.firstTime("abc"));
        System.out.println(guard.firstTime("xyz"));
    }
}
```

Viết `hasKey` rồi `set` thì hai request cùng lúc có thể cùng thấy "chưa có". Lưu ý: nếu xử lý đơn thất bại, phải xóa khóa để khách thử lại được.

</details>

### 11.3. Khó: Đếm người xem khác nhau

Đếm **số người khác nhau** xem mỗi bài viết trong ngày, với hàng triệu người. Set thì tốn nhiều bộ nhớ. Redis có kiểu **HyperLogLog**, chỉ tốn 12 KB, sai số dưới 1%. Tìm hiểu `opsForHyperLogLog()` và viết hàm ghi nhận và đếm, tự xóa sau 2 ngày.

<details>
<summary><b>Gợi ý</b></summary>

Hai phương thức `add(key, values...)` và `size(key...)`. Khóa nên chứa ngày.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// ViewCounter.java
package com.example.demo;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Component;

import java.time.Duration;
import java.time.LocalDate;

@Component
public class ViewCounter {
    private final StringRedisTemplate redis;
    public ViewCounter(StringRedisTemplate redis) { this.redis = redis; }

    public void seen(long postId, LocalDate day, String visitor) {
        String key = key(postId, day);
        redis.opsForHyperLogLog().add(key, visitor);
        redis.expire(key, Duration.ofDays(2));
    }

    public long visitors(long postId, LocalDate day) {
        return redis.opsForHyperLogLog().size(key(postId, day));
    }

    private String key(long postId, LocalDate day) { return "seen:" + postId + ":" + day; }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

import java.time.LocalDate;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        ViewCounter counter = SpringApplication.run(DemoApplication.class, args).getBean(ViewCounter.class);
        LocalDate today = LocalDate.of(2026, 12, 26);
        for (int i = 0; i < 20_000; i++) counter.seen(7, today, "khách " + i % 10_000);   // mỗi người xem 2 lần
        long result = counter.visitors(7, today);
        System.out.println("sai số dưới 2%: " + (Math.abs(result - 10_000) < 200));
    }
}
```

**Kết quả:**

```text
sai số dưới 2%: true
```

Đổi **chính xác tuyệt đối** lấy **bộ nhớ cực nhỏ**. Số lượt xem hiện "10,1 nghìn" thì không ai để ý sai số 1%.

</details>

---

## 12. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Redis là gì?</summary>

Kho dữ liệu dạng khóa và giá trị nằm trong bộ nhớ, trả lời dưới một phần nghìn giây.

</details>

<details>
<summary><b>Câu 2:</b> Redis có thay được MySQL không?</summary>

Không. Nó giữ dữ liệu tạm hoặc bản sao, còn dữ liệu gốc nằm ở database bền vững.

</details>

<details>
<summary><b>Câu 3:</b> <code>StringRedisTemplate</code> dùng để làm gì?</summary>

Đọc ghi Redis với khóa và giá trị kiểu chuỗi, có sẵn khi thêm starter.

</details>

<details>
<summary><b>Câu 4:</b> TTL là gì, vì sao luôn nên đặt?</summary>

Thời gian sống của khóa. Không đặt thì khóa nằm mãi và bộ nhớ đầy dần.

</details>

<details>
<summary><b>Câu 5:</b> Nên đặt tên khóa thế nào?</summary>

Theo dạng `loại:định-danh`, ví dụ `cart:42`, để dễ tìm và không đụng nhau.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao <code>increment</code> an toàn khi nhiều người cùng gọi?</summary>

Redis chạy từng lệnh một, nên không có hai lệnh cộng chen vào nhau.

</details>

### Kiểu dữ liệu

<details>
<summary><b>Câu 7:</b> Giỏ hàng nên dùng kiểu gì?</summary>

Hash: mỗi trường là một món, giá trị là số lượng.

</details>

<details>
<summary><b>Câu 8:</b> "10 mục xem gần nhất" dùng kiểu gì?</summary>

List: `leftPush` rồi `trim` để chỉ giữ 10 mục.

</details>

<details>
<summary><b>Câu 9:</b> Mỗi người chỉ được thích một lần thì dùng kiểu gì?</summary>

Set, vì không chứa phần tử trùng.

</details>

<details>
<summary><b>Câu 10:</b> Sorted Set hợp với việc gì?</summary>

Bảng xếp hạng: luôn xếp theo điểm, hỏi hạng của một người rất nhanh.

</details>

<details>
<summary><b>Câu 11:</b> HyperLogLog dùng khi nào?</summary>

Đếm số phần tử khác nhau với lượng rất lớn, chấp nhận sai số dưới 1%.

</details>

### Cache

<details>
<summary><b>Câu 12:</b> Vì sao dùng Redis làm cache thay cho cache trong bộ nhớ ứng dụng?</summary>

Nhiều máy chủ nhìn chung một cache, không bị lệch nhau.

</details>

<details>
<summary><b>Câu 13:</b> Chuyển <code>@Cacheable</code> sang Redis phải sửa code nào?</summary>

Không sửa service, chỉ thêm thư viện và `spring.cache.type=redis`.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao nên lưu JSON thay cho kiểu nhị phân của Java?</summary>

Đọc được bằng mắt, thêm trường mới không làm hỏng dữ liệu cũ.

</details>

<details>
<summary><b>Câu 15:</b> Cache stampede là gì?</summary>

Cache vừa hết hạn, hàng loạt request cùng lúc đổ vào database.

</details>

<details>
<summary><b>Câu 16:</b> Hai cách giảm cache stampede?</summary>

`sync = true` để một thread đi hỏi, và TTL lệch nhau ngẫu nhiên.

</details>

<details>
<summary><b>Câu 17:</b> Sửa dữ liệu thì phải làm gì với cache?</summary>

Xóa bằng `@CacheEvict`, và có TTL làm lưới đỡ.

</details>

### Bài toán

<details>
<summary><b>Câu 18:</b> OTP dùng Redis có lợi gì?</summary>

TTL tự xóa mã hết hạn, không cần tác vụ dọn dẹp.

</details>

<details>
<summary><b>Câu 19:</b> Làm sao bảo đảm OTP chỉ dùng được một lần?</summary>

Chỉ chấp nhận khi `delete(key)` trả về `true`, vì chỉ một request xóa được.

</details>

<details>
<summary><b>Câu 20:</b> Giới hạn số lần gọi API bằng Redis thế nào?</summary>

Bộ đếm cho mỗi người và mỗi cửa sổ thời gian, `increment` rồi so với giới hạn.

</details>

<details>
<summary><b>Câu 21:</b> Nên trả mã HTTP nào khi gọi quá nhiều?</summary>

`429 Too Many Requests`.

</details>

<details>
<summary><b>Câu 22:</b> <code>setIfAbsent</code> dùng để làm gì?</summary>

Đặt khóa chỉ khi chưa có, hợp để chống xử lý trùng và làm khóa phân tán.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao khóa phân tán phải có TTL?</summary>

Máy giữ khóa có thể chết. Không có TTL thì khóa kẹt mãi.

</details>

### Vận hành

<details>
<summary><b>Câu 24:</b> Redis khởi động lại có mất dữ liệu không?</summary>

Có thể mất phần chưa kịp ghi xuống đĩa, tùy cấu hình ảnh chụp hay AOF.

</details>

<details>
<summary><b>Câu 25:</b> Redis đầy bộ nhớ thì sao?</summary>

Mặc định từ chối ghi. Dùng làm cache thì nên đặt `allkeys-lru`.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao không dùng <code>KEYS *</code> trên máy chủ thật?</summary>

Nó duyệt hết mọi khóa và chặn mọi lệnh khác trong lúc chạy. Dùng `scan`.

</details>

<details>
<summary><b>Câu 27:</b> Redis chết thì làm sao để trang web vẫn chạy?</summary>

Dùng `LoggingCacheErrorHandler` để bỏ qua lỗi cache, và đặt timeout ngắn.

</details>

<details>
<summary><b>Câu 28:</b> <code>values.set("a", "2")</code> sau khi đã đặt TTL thì TTL ra sao?</summary>

Bị xóa, khóa sống mãi. Phải đặt TTL lại.

</details>

<details>
<summary><b>Câu 29:</b> Lettuce và Jedis khác nhau gì?</summary>

Hai thư viện kết nối. Lettuce là mặc định, dùng chung một kết nối. Jedis dùng pool kết nối.

</details>

<details>
<summary><b>Câu 30:</b> Lưu session vào Redis để làm gì?</summary>

Người dùng vẫn đăng nhập khi request chuyển sang máy chủ khác.

</details>

---

| [« Bài 10: Flyway](./10-flyway-migrations.md) | [Về đầu trang](#bài-11-dữ-liệu-cực-nhanh-với-redis) | [Bài 12: Spring Data REST »](./12-spring-data-rest.md) |
| :--- | :---: | ---: |
