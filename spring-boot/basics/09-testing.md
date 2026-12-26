# Bài 9: Kiểm thử tự động (Testing)

> **Spring Boot · Căn bản · Bài 9/15**
>
> "Sửa một dòng, hỏng ba chỗ khác." Ai đi làm cũng từng sợ câu này. Kiểm thử tự động là thứ giúp bạn **dám sửa code**: bấm một nút, vài giây sau biết ngay có làm hỏng gì không.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết test bằng JUnit và AssertJ, đọc được thông báo khi test hỏng
- [x] Dùng Mockito tạo đối tượng giả để kiểm thử riêng từng lớp
- [x] Kiểm thử controller, repository và cả ứng dụng, biết khi nào dùng loại nào
- [x] Viết test có ích, không phải viết cho đủ số lượng

**Bản đồ bài học:**

```mermaid
mindmap
  root((Kiểm thử))
    Công cụ
      JUnit chạy test
      AssertJ so sánh
      Mockito tạo đồ giả
    Từng lớp
      Service bằng Java thuần
      Controller bằng WebMvcTest
      Repository bằng DataJpaTest
    Cả ứng dụng
      SpringBootTest
      Testcontainers
    Viết cho tốt
      Tên rõ ràng
      Mỗi test một ý
      Không phụ thuộc nhau
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Viết test xong, **cố tình làm hỏng code** rồi chạy lại. Test không đỏ lên nghĩa là test vô dụng.
> 2. Khi dạy, bắt đầu bằng câu hỏi: "làm sao em biết code của em đúng?" Hầu hết sẽ trả lời "em chạy thử". Test là chạy thử, nhưng máy làm thay.
> 3. Bắt đầu từ service. Đó là nơi có nhiều luật nhất, và dễ kiểm thử nhất.

> [!NOTE]
> **Kiến thức cần có trước:** chia ba lớp ([bài 5](./05-layered-architecture.md)), JPA ([bài 6](./06-spring-data-jpa.md)), xử lý lỗi ([bài 7](./07-validation-and-error-handling.md)).
>
> **Về kết quả trong bài:** chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, JUnit 6, Mockito, AssertJ. Bảng tổng kết đậu, rớt trình bày giống Maven, nhưng các test được chạy bằng bộ chạy của JUnit, không phải lệnh `mvn test`.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Kim tự tháp kiểm thử](#1-kim-tự-tháp-kiểm-thử)
2. [Test đầu tiên](#2-test-đầu-tiên)
3. [Mockito: diễn viên đóng thế](#3-mockito-diễn-viên-đóng-thế)
4. [Kiểm thử controller](#4-kiểm-thử-controller)
5. [Kiểm thử repository](#5-kiểm-thử-repository)
6. [Kiểm thử cả ứng dụng](#6-kiểm-thử-cả-ứng-dụng)
7. [Một test, nhiều dữ liệu](#7-một-test-nhiều-dữ-liệu)
8. [Testcontainers: database thật cho test](#8-testcontainers-database-thật-cho-test)
9. [Viết test cho tốt](#9-viết-test-cho-tốt)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An mua lại một chung cư cũ. Hôm nọ sửa bóng đèn tầng 3 xong thì thang máy ngừng chạy, vì ai đó ngày xưa nối chung dây. Từ đó mỗi lần sửa gì, An phải đi bộ khắp mười tầng, thử từng công tắc, từng vòi nước. Mất cả buổi, mà vẫn sót.

Chú thợ già lắp cho An một **bảng đèn báo** ở phòng bảo vệ: mỗi thiết bị một bóng. Sửa xong thì liếc một cái, xanh hết là yên tâm về. Có bóng đỏ thì biết ngay hỏng ở đâu, **trước khi** dân gọi xuống.

![Đi bộ mười tầng thử từng thứ, so với liếc bảng đèn báo xanh đỏ ở phòng bảo vệ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/09-story.png)

Mỗi bóng đèn là một **test**. Bảng đèn là lệnh `./mvnw test`. Lắp bảng tốn công một lần, nhưng dùng mỗi ngày.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Unit test** | Kiểm thử một class, tách khỏi mọi thứ khác | Thử riêng một bóng đèn |
| **Integration test** | Kiểm thử nhiều phần nối với nhau | Bật cả tầng xem có chập không |
| **Assertion** | Câu khẳng định "kết quả phải là thế này" | "Đèn này phải sáng" |
| **Mock** | Đối tượng giả, bạn dặn trước nó trả lời gì | Diễn viên đóng thế |
| **Stub** | Lời dặn cho mock: "ai hỏi A thì đáp B" | Kịch bản của diễn viên |
| **Coverage** | Tỷ lệ dòng code được test chạy qua | Bao nhiêu phòng có lắp đèn báo |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Viết được test cho service và controller |
| **Lần hai** | 5, 6, 7, 9 | Kiểm thử database, cả ứng dụng, và viết test cho tốt |
| **Khi ôn phỏng vấn** | 8 | Nói được về Testcontainers |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Kim tự tháp kiểm thử

![Kim tự tháp: đáy rộng là nhiều unit test nhanh, giữa là test từng lớp, đỉnh là ít test cả ứng dụng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/09-pyramid.png)

| Tầng | Kiểm thử gì | Tốc độ | Bao nhiêu |
| :--- | :--- | :--- | :--- |
| **Đáy:** unit test | Một class, thường là service | Mili giây | Nhiều nhất |
| **Giữa:** test từng lớp | Controller với HTTP giả, repository với database | Vài giây | Vừa phải |
| **Đỉnh:** cả ứng dụng | Mọi thứ nối vào nhau | Chậm nhất | Vài kịch bản quan trọng |

Vì sao không viết toàn loại ở đỉnh cho chắc? Vì chúng **chậm**, và khi đỏ thì không biết hỏng ở đâu. Một test ở đáy đỏ lên là chỉ đúng vào phương thức có lỗi.

**Cần thư viện gì?** Project tạo từ start.spring.io có sẵn các starter kiểm thử (`spring-boot-starter-webmvc-test`, thêm `spring-boot-starter-data-jpa-test` nếu dùng JPA). Chúng mang theo JUnit, AssertJ và Mockito.

**File test đặt ở đâu?** Trong `src/test/java`, **cùng package** với class được kiểm thử, tên thêm chữ `Test`:

```text
src/main/java/com/example/demo/book/PricingService.java
src/test/java/com/example/demo/book/PricingServiceTest.java
```

---

## 2. Test đầu tiên

Class cần kiểm thử, lấy từ [bài 5](./05-layered-architecture.md#142-vừa-báo-giá-theo-số-lượng): mua từ 10 cuốn giảm 5%, từ 50 cuốn giảm 10%.

```java
package com.example.demo.book;

import org.springframework.stereotype.Service;

@Service
public class PricingService {

    public long total(int price, int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException("quantity must be positive");
        }
        int discount = quantity >= 50 ? 10 : quantity >= 10 ? 5 : 0;
        return (long) price * quantity * (100 - discount) / 100;
    }
}
```

```java
package com.example.demo.book;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import org.junit.jupiter.api.Test;

class PricingServiceTest {

    private final PricingService pricing = new PricingService();      // không cần Spring

    @Test
    void nineCopiesHaveNoDiscount() {
        assertThat(pricing.total(38000, 9)).isEqualTo(342000);
    }

    @Test
    void tenCopiesGetFivePercentOff() {
        assertThat(pricing.total(38000, 10)).isEqualTo(361000);
    }

    @Test
    void zeroCopiesIsRejected() {
        assertThatThrownBy(() -> pricing.total(38000, 0))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessage("quantity must be positive");
    }
}
```

- `@Test`: đây là một bài kiểm tra. JUnit tự tìm và chạy.
- `assertThat(thực tế).isEqualTo(mong đợi)`: đọc xuôi như câu nói.
- Mỗi `@Test` chạy trên một object **mới tinh**, nên không ảnh hưởng nhau.

Chạy: bấm nút tam giác xanh cạnh tên class, hoặc gõ `./mvnw test`:

**Kết quả:**

```text
[INFO]  T E S T S
[INFO] Running com.example.demo.book.PricingServiceTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.demo.book.PricingServiceTest
[INFO] Results:
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

**Giờ làm hỏng có chủ đích.** Đổi `quantity >= 10` thành `quantity > 10`, một lỗi rất hay gặp ngoài đời:

**Kết quả:**

```text
[INFO]  T E S T S
[INFO] Running com.example.demo.book.PricingServiceTest
[ERROR] Tests run: 3, Failures: 1, Errors: 0, Skipped: 0 <<< FAILURE! -- in com.example.demo.book.PricingServiceTest
[INFO] Results:
[ERROR] Failures:
[ERROR]   PricingServiceTest.tenCopiesGetFivePercentOff:19
expected: 361000L
 but was: 380000L
[ERROR] Tests run: 3, Failures: 1, Errors: 0, Skipped: 0
[INFO] BUILD FAILURE
```

Đọc phần `Failures`: test nào, dòng nào, **mong đợi** gì, **thực tế** ra gì. Tên test đặt rõ ràng thì chưa cần mở code cũng đoán được lỗi.

> [!TIP]
> **Luôn thử ở ranh giới.** Luật là "từ 10 cuốn" thì phải có test cho 9 và 10. Test với 5 và 20 đều xanh cả khi code sai như trên.

**Mỗi test có ba phần**, cách nhau một dòng trống cho dễ đọc: chuẩn bị (*given*), làm (*when*), kiểm tra (*then*).

---

## 3. Mockito: diễn viên đóng thế

`BookService` cần `BookRepository`, mà repository thật cần MySQL. Ta chỉ muốn kiểm tra **luật** trong service, không muốn bật database. Hãy đưa cho nó một repository **giả**.

```java
package com.example.demo.book;

import com.example.demo.error.ConflictException;
import com.example.demo.error.NotFoundException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class BookService {

    private final BookRepository books;

    public BookService(BookRepository books) {
        this.books = books;
    }

    @Transactional(readOnly = true)
    public BookResponse findById(long id) {
        return books.findById(id).map(BookResponse::from)
                .orElseThrow(() -> new NotFoundException("book " + id + " not found"));
    }

    @Transactional
    public BookResponse create(BookRequest request) {
        if (books.existsByTitleIgnoreCase(request.title())) {
            throw new ConflictException("book already exists: " + request.title());
        }
        return BookResponse.from(books.save(new Book(request.title(), request.price(), request.stock())));
    }

    @Transactional
    public BookResponse sell(long id, int quantity) {
        Book book = books.findById(id).orElseThrow(() -> new NotFoundException("book " + id + " not found"));
        if (book.getStock() < quantity) {
            throw new ConflictException("only " + book.getStock() + " left");
        }
        book.setStock(book.getStock() - quantity);
        return BookResponse.from(book);
    }
}
```

```java
package com.example.demo.book;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import com.example.demo.error.ConflictException;
import com.example.demo.error.NotFoundException;
import java.util.Optional;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class BookServiceTest {

    @Mock BookRepository books;                    // repository giả
    @InjectMocks BookService service;              // service thật, được đưa repository giả vào

    @Test
    void sellReducesStock() {
        when(books.findById(1L)).thenReturn(Optional.of(new Book("Tắt đèn", 38000, 5)));   // lời dặn

        BookResponse result = service.sell(1, 3);

        assertThat(result.stock()).isEqualTo(2);
    }

    @Test
    void cannotSellMoreThanStock() {
        when(books.findById(1L)).thenReturn(Optional.of(new Book("Tắt đèn", 38000, 2)));

        assertThatThrownBy(() -> service.sell(1, 3))
                .isInstanceOf(ConflictException.class)
                .hasMessage("only 2 left");
    }

    @Test
    void sellUnknownBookFails() {
        when(books.findById(99L)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> service.sell(99, 1)).isInstanceOf(NotFoundException.class);
    }

    @Test
    void duplicateTitleIsNeverSaved() {
        when(books.existsByTitleIgnoreCase("Tắt đèn")).thenReturn(true);

        assertThatThrownBy(() -> service.create(new BookRequest("Tắt đèn", 38000, 5)))
                .isInstanceOf(ConflictException.class);

        verify(books, never()).save(any());        // chắc chắn save KHÔNG được gọi
    }
}
```

![Service thật nói chuyện với repository giả, repository giả trả lời theo lời dặn trong test](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/09-mock.png)

**Kết quả:**

```text
[INFO]  T E S T S
[INFO] Running com.example.demo.book.BookServiceTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.demo.book.BookServiceTest
[INFO] Results:
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

| Viết | Nghĩa |
| :--- | :--- |
| `@Mock` | Tạo một đối tượng giả |
| `@InjectMocks` | Tạo đối tượng thật, đưa các mock vào constructor |
| `when(...).thenReturn(...)` | Dặn mock: ai hỏi thế này thì đáp thế kia |
| `when(...).thenThrow(...)` | Dặn mock ném lỗi |
| `verify(books).save(any())` | Kiểm tra phương thức đó **đã được gọi** |

Không dặn gì thì mock trả về giá trị rỗng: `null`, `0`, `false`, danh sách rỗng, hoặc `Optional` rỗng.

> [!WARNING]
> **Đừng giả mọi thứ.** Class chỉ chứa dữ liệu (`Book`) hoặc chỉ tính toán (`PricingService`) thì dùng **bản thật**. Chỉ giả những gì chậm hoặc ở bên ngoài: database, gửi email, gọi API khác. Test toàn mock thì chỉ đang kiểm tra lời dặn của chính bạn.

---

## 4. Kiểm thử controller

Test ở trên không biết gì về HTTP: địa chỉ đúng chưa, `@Valid` có chạy không, mã trả về là gì. `@WebMvcTest` bật **chỉ phần web**, còn service là giả:

```java
package com.example.demo.book;

import jakarta.validation.Valid;
import java.net.URI;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/books")
public class BookController {

    private final BookService service;

    public BookController(BookService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    public BookResponse findById(@PathVariable long id) {
        return service.findById(id);
    }

    @PostMapping
    public ResponseEntity<BookResponse> create(@Valid @RequestBody BookRequest request) {
        BookResponse saved = service.create(request);
        return ResponseEntity.created(URI.create("/api/books/" + saved.id())).body(saved);
    }

    @PostMapping("/{id}/sell")
    public BookResponse sell(@PathVariable long id, @RequestParam int quantity) {
        return service.sell(id, quantity);
    }
}
```

```java
package com.example.demo.book;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.verifyNoInteractions;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

import com.example.demo.error.NotFoundException;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

@WebMvcTest(BookController.class)
class BookControllerTest {

    @Autowired MockMvc mvc;                        // gửi yêu cầu giả, không cần bật server
    @MockitoBean BookService service;              // service giả, đặt vào kho của Spring

    @Test
    void returnsBookAsJson() throws Exception {
        when(service.findById(1)).thenReturn(new BookResponse(1L, "Tắt đèn", 38000, 5));

        mvc.perform(get("/api/books/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.title").value("Tắt đèn"))
                .andExpect(jsonPath("$.price").value(38000));
    }

    @Test
    void unknownBookIs404() throws Exception {
        when(service.findById(99)).thenThrow(new NotFoundException("book 99 not found"));

        mvc.perform(get("/api/books/99"))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.detail").value("book 99 not found"));
    }

    @Test
    void createReturns201AndLocation() throws Exception {
        when(service.create(any())).thenReturn(new BookResponse(7L, "Số đỏ", 62000, 3));

        mvc.perform(post("/api/books").contentType(MediaType.APPLICATION_JSON)
                        .content("{\"title\":\"Số đỏ\",\"price\":62000,\"stock\":3}"))
                .andExpect(status().isCreated())
                .andExpect(header().string("Location", "/api/books/7"));
    }

    @Test
    void invalidBodyNeverReachesService() throws Exception {
        mvc.perform(post("/api/books").contentType(MediaType.APPLICATION_JSON)
                        .content("{\"title\":\" \",\"price\":-1,\"stock\":3}"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.errors.title").exists())
                .andExpect(jsonPath("$.errors.price").exists());

        verifyNoInteractions(service);
    }
}
```

**Kết quả:**

```text
[INFO] Running com.example.demo.book.BookControllerTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.demo.book.BookControllerTest
[INFO] Results:
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

`jsonPath("$.errors.title")`: dấu `$` là gốc của JSON, rồi đi vào từng cấp bằng dấu chấm. Phần tử của mảng là `$[0].title`.

> **`@Mock` hay `@MockitoBean`?** `@Mock` tạo đồ giả cho test **không có** Spring. `@MockitoBean` đặt đồ giả **vào kho của Spring**, thay cho bean thật. Bài viết cũ dùng `@MockBean`, từ Spring Boot 4 đã bị bỏ.

> **Cách viết mới hơn:** Spring có thêm `MockMvcTester` để viết theo kiểu AssertJ, ví dụ `assertThat(mvc.get().uri("/api/books/1")).hasStatusOk();`. `MockMvc` vẫn phổ biến nhất trong các dự án hiện nay.

---

## 5. Kiểm thử repository

Phương thức đặt theo tên thì Spring đã kiểm tra lúc khởi động. Cái đáng kiểm thử là **`@Query` tự viết**. `@DataJpaTest` bật chỉ phần JPA:

```java
package com.example.demo.book;

import static org.assertj.core.api.Assertions.assertThat;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;

@DataJpaTest
class BookRepositoryTest {

    @Autowired BookRepository books;

    @Test
    void findSoldOutReturnsOnlyBooksWithoutStock() {
        books.save(new Book("Số đỏ", 62000, 0));
        books.save(new Book("Tắt đèn", 38000, 5));
        books.save(new Book("Chí Phèo", 35000, 0));

        assertThat(books.findSoldOut()).extracting(Book::getTitle).containsExactly("Chí Phèo", "Số đỏ");
    }

    @Test
    void databaseIsEmptyAgain() {
        assertThat(books.count()).isZero();        // dữ liệu của test kia đã được dọn
    }
}
```

**Kết quả:**

```text
[INFO] Running com.example.demo.book.BookRepositoryTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.demo.book.BookRepositoryTest
[INFO] Results:
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

Test thứ hai cho thấy một điều hay: `@DataJpaTest` bọc mỗi test trong một **transaction rồi hoàn lại** ở cuối. Test nào cũng bắt đầu với database sạch, chạy thứ tự nào cũng được.

**Database nào được dùng?** Có H2 trong project thì mặc định dùng H2, một database nhỏ chạy trong bộ nhớ:

```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>test</scope>
</dependency>
```

Nhanh và tiện, nhưng H2 **không phải** MySQL. Câu SQL riêng của MySQL, cách so sánh chữ có dấu, khóa... đều có thể khác. Muốn chắc chắn thì xem mục 8.

---

## 6. Kiểm thử cả ứng dụng

`@SpringBootTest` bật **mọi thứ** như thật: controller, service, repository, database. Viết theo kịch bản của người dùng:

```java
package com.example.demo.book;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.transaction.annotation.Transactional;

@SpringBootTest
@AutoConfigureMockMvc
@Transactional                                     // dọn dữ liệu sau mỗi test
class BookFlowTest {

    @Autowired MockMvc mvc;
    @Autowired BookRepository books;

    @Test
    void sellUntilSoldOut() throws Exception {
        mvc.perform(post("/api/books").contentType(MediaType.APPLICATION_JSON)
                        .content("{\"title\":\"Tắt đèn\",\"price\":38000,\"stock\":3}"))
                .andExpect(status().isCreated());
        long id = books.findAll().get(0).getId();

        mvc.perform(post("/api/books/" + id + "/sell").param("quantity", "3"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.stock").value(0));

        mvc.perform(post("/api/books/" + id + "/sell").param("quantity", "1"))
                .andExpect(status().isConflict());
    }
}
```

Giờ chạy **toàn bộ** test của project:

**Kết quả:**

```text
[INFO]  T E S T S
[INFO] Running com.example.demo.book.BookControllerTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.demo.book.BookControllerTest
[INFO] Running com.example.demo.book.BookServiceTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.demo.book.BookServiceTest
[INFO] Running com.example.demo.book.BookFlowTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.demo.book.BookFlowTest
[INFO] Running com.example.demo.book.BookRepositoryTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.demo.book.BookRepositoryTest
[INFO] Running com.example.demo.book.PricingServiceTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.demo.book.PricingServiceTest
[INFO] Results:
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

**Chọn loại nào?**

| Muốn kiểm tra | Dùng |
| :--- | :--- |
| Luật, tính toán | JUnit thường, thêm Mockito nếu cần |
| Địa chỉ, `@Valid`, mã trạng thái, JSON | `@WebMvcTest` |
| Câu `@Query` | `@DataJpaTest` |
| Vài kịch bản quan trọng nhất từ đầu tới cuối | `@SpringBootTest` |

> **Bật Spring tốn vài giây, có 50 class test thì sao?** Spring **dùng lại** một lần bật cho những class có cấu hình giống nhau. Mỗi bộ `@MockitoBean` khác nhau là một lần bật mới, nên đừng thêm bừa.

---

## 7. Một test, nhiều dữ liệu

Kiểm tra năm mức số lượng mà viết năm phương thức thì dài. Dùng `@ParameterizedTest`:

```java
package com.example.demo.book;

import static org.assertj.core.api.Assertions.assertThat;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class PricingTableTest {

    @ParameterizedTest(name = "{0} copies cost {1}")
    @CsvSource({
            "1,   38000",
            "9,   342000",
            "10,  361000",
            "49,  1768900",
            "50,  1710000"
    })
    void totalFollowsPriceTable(int quantity, long expected) {
        assertThat(new PricingService().total(38000, quantity)).isEqualTo(expected);
    }
}
```

IntelliJ hiện từng dòng dữ liệu như một test riêng:

**Kết quả:**

```text
PASS  "1" copies cost "38000"
PASS  "9" copies cost "342000"
PASS  "10" copies cost "361000"
PASS  "49" copies cost "1768900"
PASS  "50" copies cost "1710000"
```

Nhìn bảng này, bạn có thấy gì lạ không? Mua **50** cuốn (1.710.000) lại **rẻ hơn** mua 49 cuốn (1.768.900). Code không sai, nhưng **luật** có vấn đề, đáng mang đi hỏi lại sếp. Viết test đôi khi giúp phát hiện những chuyện như vậy.

Dữ liệu là một danh sách đơn giản thì dùng `@ValueSource(ints = {0, -1, -100})`.

---

## 8. Testcontainers: database thật cho test

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Muốn test chạy với **MySQL thật**, đúng phiên bản như máy chủ, mà không ai phải tự cài? **Testcontainers** dùng Docker bật một MySQL mới lúc bắt đầu test, xong thì xóa đi:

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)   // đừng thay bằng H2
@Testcontainers
class BookRepositoryMySqlTest {

    @Container
    @ServiceConnection                       // tự nối spring.datasource.* vào container này
    static MySQLContainer mysql = new MySQLContainer("mysql:8.4");

    @Autowired BookRepository books;

    // ... các test như bình thường
}
```

(Cần Docker đang chạy, và thêm `spring-boot-testcontainers` cùng module MySQL của Testcontainers vào `pom.xml` với `scope` là `test`. Đoạn này viết theo tài liệu, chưa chạy thử. Tên package của `MySQLContainer` khác nhau giữa các bản, để IntelliJ tự thêm `import`.)

| | H2 | Testcontainers |
| :--- | :--- | :--- |
| Tốc độ | Rất nhanh | Thêm vài giây lúc bật |
| Giống máy chủ thật | Gần giống | **Giống hệt** |
| Cần Docker | Không | Có |
| Nên dùng khi | Mới học, truy vấn đơn giản | Dự án thật |

---

## 9. Viết test cho tốt

**Tên test là một câu mô tả hành vi**, không phải tên phương thức:

| Chưa tốt | Tốt |
| :--- | :--- |
| `testSell()` | `cannotSellMoreThanStock()` |
| `test1()` | `duplicateTitleIsNeverSaved()` |

Hoặc viết tiếng Việt bằng `@DisplayName("không bán quá số sách còn lại")`.

**Năm thói quen nên có:**

1. **Mỗi test một ý.** Đỏ lên là biết ngay hỏng gì.
2. **Không phụ thuộc nhau.** Chạy riêng, chạy lẫn lộn đều phải xanh.
3. **Kiểm tra kết quả, không kiểm tra cách làm.** Test bắt bẻ service gọi phương thức nào theo thứ tự nào thì sửa code tí là đỏ, dù kết quả vẫn đúng.
4. **Tìm thấy lỗi thì viết test trước, sửa sau.** Test đỏ chứng minh bạn đã hiểu lỗi, và lỗi đó không bao giờ quay lại nữa.
5. **Không để test lúc xanh lúc đỏ.** Nguyên nhân thường là ngày giờ hiện tại, số ngẫu nhiên, hoặc mạng.

> [!NOTE]
> **Coverage bao nhiêu là đủ?** Đừng chạy theo 100%. Kiểm thử getter chẳng để làm gì. Hãy ưu tiên nơi có **luật**, nơi **từng có lỗi**, và nơi **sai là mất tiền**. Coverage cao mà không có `assert` nào thì vẫn vô nghĩa.

**Test chạy ở đâu?** Trên máy bạn trước khi đẩy code, và **tự động trên GitHub Actions** mỗi lần đẩy ([bài về CI/CD](../../devops/docker/09-deployment-and-ci-cd.md)). Đỏ thì không cho gộp vào nhánh chính.

---

## 10. Đoán kết quả

### 10.1. Xanh hay đỏ?

```java
@Test
void sellWorks() {
    when(books.findById(1L)).thenReturn(Optional.of(new Book("Tắt đèn", 38000, 5)));
    service.sell(1, 3);
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Xanh**, nhưng gần như vô dụng: không có `assert` nào. Dù `sell` có quên trừ kho, test vẫn xanh. Nó chỉ chứng minh "không ném lỗi".

</details>

### 10.2. Mock trả về gì?

Không dặn gì cả, gọi `books.findById(1L)` và `books.existsByTitleIgnoreCase("x")` trên `@Mock BookRepository`.

<details>
<summary><b>Xem đáp án</b></summary>

`Optional` rỗng và `false`. Mockito chọn giá trị "rỗng" phù hợp với từng kiểu trả về. Với kiểu object thường thì là `null`, nên quên dặn hay dẫn tới `NullPointerException`.

</details>

### 10.3. Vì sao chạy riêng thì xanh, chạy chung thì đỏ?

```java
static List<String> cart = new ArrayList<>();

@Test void addOne()  { cart.add("A"); assertThat(cart).hasSize(1); }
@Test void addTwo()  { cart.add("B"); cart.add("C"); assertThat(cart).hasSize(2); }
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0
```

`static` làm cả hai test dùng chung một danh sách. Test chạy sau thấy đồ của test trước. Bỏ `static` là xong, vì JUnit tạo object mới cho mỗi test.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | JUnit không tìm thấy test | Quên `@Test`, đặt nhầm thư mục `main`, hoặc tên class không kết thúc bằng `Test`/`Tests` |
| 2 | Import nhầm `org.junit.Test` | Đó là JUnit 4. Đúng là `org.junit.jupiter.api.Test` |
| 3 | `NullPointerException` ngay trong service khi test | Quên `@ExtendWith(MockitoExtension.class)`, hoặc quên dặn mock |
| 4 | `UnnecessaryStubbingException` | Dặn mock một điều không ai hỏi tới. Xóa lời dặn thừa |
| 5 | `@WebMvcTest` báo thiếu bean `BookService` | Thêm `@MockitoBean` cho nó |
| 6 | `Unable to find a @SpringBootConfiguration` | Package của test không nằm trong package của `DemoApplication` |
| 7 | Dùng `@SpringBootTest` cho mọi thứ | Chậm. Service thì dùng JUnit thường |
| 8 | Test phụ thuộc giờ hiện tại, tự nhiên đỏ vào cuối tháng | Đưa `Clock` vào constructor, test dùng `Clock.fixed(...)` |
| 9 | Sửa test cho xanh thay vì sửa code | Hỏi trước: test sai hay code sai? |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - Test giúp bạn **dám sửa code**. Nhiều unit test nhanh ở đáy, ít test cả ứng dụng ở đỉnh.
> - **JUnit** chạy test, **AssertJ** so sánh, **Mockito** tạo đồ giả.
> - Service: Java thường và `@Mock`. Controller: `@WebMvcTest` và `@MockitoBean`. `@Query`: `@DataJpaTest`. Cả luồng: `@SpringBootTest`.
> - Chỉ giả những thứ **chậm** hoặc **ở bên ngoài**.
> - Luôn thử **ranh giới**: 9 và 10, 0 và số âm, danh sách rỗng.
> - Test không có `assert` là test vô dụng. Hãy cố tình làm hỏng code để thử test.
> - Tìm ra lỗi: viết test đỏ trước, sửa sau.

**Trả lời phỏng vấn trong 30 giây:** *"Em viết test theo kim tự tháp. Nhiều nhất là unit test cho service bằng JUnit và Mockito, giả repository để chạy nhanh và không cần database. Với controller, em dùng @WebMvcTest cùng MockMvc để kiểm tra địa chỉ, validation và mã trạng thái, còn service thì thay bằng @MockitoBean. Câu @Query phức tạp thì dùng @DataJpaTest, mỗi test tự hoàn lại dữ liệu. Cuối cùng là vài kịch bản quan trọng với @SpringBootTest, dùng Testcontainers để chạy trên đúng loại database của máy chủ. Khi gặp lỗi, em viết một test tái hiện lỗi trước rồi mới sửa."*

**Học sâu hơn chủ đề này:** [Kiểm thử chuyên sâu](../advanced/07-testing-in-depth.md).

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** sau mỗi bài, sửa hỏng code theo ba cách khác nhau. Test của bạn bắt được mấy cách?

### 13.1. Dễ: Kiểm thử phí giao hàng

Luật: đơn từ 300.000 được miễn phí, còn lại 25.000, tổng tiền âm thì báo lỗi. Viết `ShippingService.fee(int total)` và ít nhất bốn test.

<details>
<summary><b>Gợi ý</b></summary>

Ranh giới nằm ở đâu? Hai con số cần thử nhất là 299.999 và 300.000.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

public class ShippingService {
    public int fee(int total) {
        if (total < 0) {
            throw new IllegalArgumentException("total must not be negative");
        }
        return total >= 300_000 ? 0 : 25_000;
    }
}
```

```java
package com.example.demo;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class ShippingServiceTest {

    private final ShippingService shipping = new ShippingService();

    @ParameterizedTest(name = "total {0} -> fee {1}")
    @CsvSource({"0, 25000", "299999, 25000", "300000, 0", "1000000, 0"})
    void feeDependsOnTotal(int total, int expected) {
        assertThat(shipping.fee(total)).isEqualTo(expected);
    }

    @Test
    void negativeTotalIsRejected() {
        assertThatThrownBy(() -> shipping.fee(-1)).isInstanceOf(IllegalArgumentException.class);
    }
}
```

**Kết quả:**

```text
PASS  negativeTotalIsRejected()
PASS  total "0" -> fee "25000"
PASS  total "299999" -> fee "25000"
PASS  total "300000" -> fee "0"
PASS  total "1000000" -> fee "0"
```

</details>

### 13.2. Vừa: Đặt hàng có gửi thông báo

`OrderService.place(String customer, long bookId)` gọi `books.sell(bookId, 1)`, rồi gọi `notifier.send(customer, "Order confirmed")`. Viết hai test: bán được thì **có** gửi thông báo, hết hàng thì **không** gửi.

<details>
<summary><b>Gợi ý</b></summary>

Giả cả `BookService` lẫn `Notifier`. Dùng `thenThrow` cho trường hợp hết hàng, và `verify(..., never())`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo.book;

public class OrderService {

    public interface Notifier {
        void send(String to, String text);
    }

    private final BookService books;
    private final Notifier notifier;

    public OrderService(BookService books, Notifier notifier) {
        this.books = books;
        this.notifier = notifier;
    }

    public void place(String customer, long bookId) {
        books.sell(bookId, 1);
        notifier.send(customer, "Order confirmed");
    }
}
```

```java
package com.example.demo.book;

import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.verifyNoInteractions;
import static org.mockito.Mockito.when;

import com.example.demo.error.ConflictException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock BookService books;
    @Mock OrderService.Notifier notifier;
    @InjectMocks OrderService orders;

    @Test
    void customerIsNotifiedAfterOrder() {
        orders.place("An", 1);

        verify(notifier).send("An", "Order confirmed");
    }

    @Test
    void noNotificationWhenSoldOut() {
        when(books.sell(1, 1)).thenThrow(new ConflictException("only 0 left"));

        assertThatThrownBy(() -> orders.place("An", 1)).isInstanceOf(ConflictException.class);

        verifyNoInteractions(notifier);
    }
}
```

**Kết quả:**

```text
PASS  customerIsNotifiedAfterOrder()
PASS  noNotificationWhenSoldOut()
```

Thử đổi chỗ hai dòng trong `place`: test thứ hai đỏ ngay. Nó đang bảo vệ đúng một luật thật: không báo "đã xác nhận" khi chưa chắc bán được.

</details>

### 13.3. Khó: Khuyến mãi cuối tuần

Thứ bảy và chủ nhật giảm 20%. Viết `WeekendPricing.total(int price)` sao cho test chạy **ngày nào cũng ra cùng kết quả**.

<details>
<summary><b>Gợi ý</b></summary>

Gọi thẳng `LocalDate.now()` thì test phụ thuộc hôm nay là thứ mấy. Hãy nhận một `Clock` qua constructor và gọi `LocalDate.now(clock)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import java.time.Clock;
import java.time.DayOfWeek;
import java.time.LocalDate;

public class WeekendPricing {

    private final Clock clock;

    public WeekendPricing(Clock clock) {
        this.clock = clock;
    }

    public int total(int price) {
        DayOfWeek day = LocalDate.now(clock).getDayOfWeek();
        boolean weekend = day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY;
        return weekend ? price * 80 / 100 : price;
    }
}
```

```java
package com.example.demo;

import static org.assertj.core.api.Assertions.assertThat;

import java.time.Clock;
import java.time.Instant;
import java.time.ZoneId;
import org.junit.jupiter.api.Test;

class WeekendPricingTest {

    private static final ZoneId VN = ZoneId.of("Asia/Ho_Chi_Minh");

    private WeekendPricing at(String instant) {
        return new WeekendPricing(Clock.fixed(Instant.parse(instant), VN));      // đồng hồ đứng yên
    }

    @Test
    void saturdayIsCheaper() {
        assertThat(at("2026-12-26T03:00:00Z").total(100_000)).isEqualTo(80_000);
    }

    @Test
    void fridayIsFullPrice() {
        assertThat(at("2026-12-25T03:00:00Z").total(100_000)).isEqualTo(100_000);
    }

    @Test
    void lateFridayInUtcIsAlreadySaturdayInVietnam() {
        assertThat(at("2026-12-25T18:00:00Z").total(100_000)).isEqualTo(80_000);
    }
}
```

**Kết quả:**

```text
PASS  fridayIsFullPrice()
PASS  saturdayIsCheaper()
PASS  lateFridayInUtcIsAlreadySaturdayInVietnam()
```

Test thứ ba bắt một lỗi rất khó thấy: máy chủ chạy giờ UTC thì 1 giờ sáng thứ bảy ở Việt Nam vẫn là thứ sáu. Trong ứng dụng thật, khai báo `@Bean Clock clock() { return Clock.system(ZoneId.of("Asia/Ho_Chi_Minh")); }`.

</details>

---

## 14. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Lợi ích lớn nhất của kiểm thử tự động là gì?</summary>

Biết ngay thay đổi vừa rồi có làm hỏng chỗ khác không, nên dám sửa code.

</details>

<details>
<summary><b>Câu 2:</b> Unit test khác integration test thế nào?</summary>

Unit test kiểm tra một class tách biệt. Integration test kiểm tra nhiều phần nối với nhau.

</details>

<details>
<summary><b>Câu 3:</b> Kim tự tháp kiểm thử khuyên điều gì?</summary>

Nhiều unit test nhanh ở đáy, ít test cả ứng dụng ở đỉnh. Làm ngược lại thì mỗi lần chạy mất nhiều phút, và khi đỏ thì khó biết hỏng ở đâu.

</details>

<details>
<summary><b>Câu 4:</b> File test đặt ở đâu?</summary>

Trong `src/test/java`, cùng package với class được kiểm thử.

</details>

<details>
<summary><b>Câu 5:</b> JUnit, AssertJ, Mockito mỗi cái làm gì?</summary>

JUnit chạy test, AssertJ viết câu khẳng định, Mockito tạo đối tượng giả.

</details>

<details>
<summary><b>Câu 6:</b> Given, when, then là gì?</summary>

Ba phần của một test: chuẩn bị, thực hiện, kiểm tra. Chừa một dòng trống giữa ba phần là đủ dễ đọc. Còn gọi là arrange, act, assert.

</details>

### Mockito

<details>
<summary><b>Câu 7:</b> Mock là gì?</summary>

Đối tượng giả, trả lời theo những gì ta dặn trước. Ví dụ mock của `BookRepository` trả về đúng một cuốn sách mà không cần database nào.

</details>

<details>
<summary><b>Câu 8:</b> <code>when(x.f()).thenReturn(y)</code> nghĩa là gì?</summary>

Khi gọi `x.f()` thì mock trả về `y`. Chưa dặn gì thì mock trả về giá trị rỗng: `null`, 0, `false`, danh sách rỗng, `Optional` rỗng.

</details>

<details>
<summary><b>Câu 9:</b> <code>verify(notifier).send(...)</code> kiểm tra điều gì?</summary>

Phương thức `send` đã được gọi với đúng tham số đó. Không được gọi, hoặc gọi hai lần, thì test đều đỏ. Muốn cho phép nhiều lần thì thêm `times(2)`.

</details>

<details>
<summary><b>Câu 10:</b> Làm sao kiểm tra một phương thức không được gọi?</summary>

`verify(mock, never()).method(...)` hoặc `verifyNoInteractions(mock)`.

</details>

<details>
<summary><b>Câu 11:</b> Nên giả những thứ nào?</summary>

Những thứ chậm hoặc ở bên ngoài: database, email, API khác. Còn những class tính toán của chính mình thì dùng bản thật.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao không nên giả class chỉ tính toán?</summary>

Dùng bản thật vừa dễ vừa kiểm tra được nhiều hơn, giả đi thì chỉ kiểm tra lời dặn của mình.

</details>

<details>
<summary><b>Câu 13:</b> <code>@InjectMocks</code> làm gì?</summary>

Tạo đối tượng thật cần kiểm thử và đưa các mock vào. Nó gọi constructor của class với các `@Mock` đang có. Viết tay `new OrderService(repo, notifier)` cũng tốt và rõ ràng hơn.

</details>

### Kiểm thử trong Spring Boot

<details>
<summary><b>Câu 14:</b> <code>@WebMvcTest</code> bật những gì?</summary>

Chỉ phần web: controller, xử lý lỗi, validation. Không có service, repository.

</details>

<details>
<summary><b>Câu 15:</b> <code>MockMvc</code> dùng để làm gì?</summary>

Gửi yêu cầu HTTP giả vào controller mà không cần bật server.

</details>

<details>
<summary><b>Câu 16:</b> <code>@Mock</code> khác <code>@MockitoBean</code> thế nào?</summary>

`@Mock` dùng khi không có Spring. `@MockitoBean` đặt mock vào kho của Spring thay cho bean thật.

</details>

<details>
<summary><b>Câu 17:</b> <code>@DataJpaTest</code> dùng để làm gì?</summary>

Kiểm thử repository, chỉ bật phần JPA và database. Hợp để kiểm tra các câu `@Query` tự viết và tên phương thức dài. Những phương thức có sẵn như `save` thì không cần thử.

</details>

<details>
<summary><b>Câu 18:</b> Sau mỗi test với <code>@DataJpaTest</code>, dữ liệu ra sao?</summary>

Được hoàn lại, vì mỗi test nằm trong một transaction bị rollback.

</details>

<details>
<summary><b>Câu 19:</b> Khi nào dùng <code>@SpringBootTest</code>?</summary>

Cho vài kịch bản quan trọng cần kiểm tra mọi phần nối với nhau.

</details>

<details>
<summary><b>Câu 20:</b> <code>jsonPath("$[0].title")</code> trỏ tới đâu?</summary>

Trường `title` của phần tử đầu tiên trong mảng JSON. Dấu `$` là gốc của JSON. `$.length()` cho biết mảng có bao nhiêu phần tử.

</details>

<details>
<summary><b>Câu 21:</b> Testcontainers giải quyết việc gì?</summary>

Bật database thật bằng Docker cho test, giống hệt máy chủ. Test chạy xong thì container tự bị xóa. Đổi lại, máy chạy test phải có Docker.

</details>

<details>
<summary><b>Câu 22:</b> Nhược điểm của H2 khi kiểm thử?</summary>

Không giống hệt MySQL, có thể xanh trên H2 mà lỗi trên MySQL.

</details>

### Viết test tốt

<details>
<summary><b>Câu 23:</b> Vì sao phải thử ở ranh giới?</summary>

Lỗi hay nằm ở đó, ví dụ nhầm `>` với `>=`. Luật "mua từ 5 cuốn được giảm giá" thì hãy thử với 4, 5 và 6.

</details>

<details>
<summary><b>Câu 24:</b> Test không có câu khẳng định nào thì có ích không?</summary>

Gần như không, nó chỉ chứng minh code không ném lỗi. Nó luôn xanh dù kết quả sai, nên còn nguy hiểm hơn là không có test vì tạo cảm giác yên tâm.

</details>

<details>
<summary><b>Câu 25:</b> Tên test nên đặt thế nào?</summary>

Mô tả hành vi mong đợi, như `cannotSellMoreThanStock`. Đọc danh sách tên test phải hiểu được class làm những gì, mà không cần mở code.

</details>

<details>
<summary><b>Câu 26:</b> <code>@ParameterizedTest</code> dùng khi nào?</summary>

Khi muốn chạy cùng một test với nhiều bộ dữ liệu. Ghép với `@CsvSource({"4, 0", "5, 10"})`: mỗi dòng là một lần chạy riêng, đỏ dòng nào thấy ngay dòng đó.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao các test không được phụ thuộc nhau?</summary>

Thứ tự chạy không cố định, một test hỏng sẽ kéo theo những test khác.

</details>

<details>
<summary><b>Câu 28:</b> Kiểm thử code phụ thuộc ngày giờ thế nào?</summary>

Đưa `Clock` vào constructor và dùng `Clock.fixed` trong test.

</details>

<details>
<summary><b>Câu 29:</b> Phát hiện lỗi thì nên làm gì trước?</summary>

Viết một test tái hiện lỗi, thấy nó đỏ, rồi mới sửa. Nếu test không đỏ thì bạn chưa hiểu đúng lỗi. Sửa xong, nó ở lại canh cho lỗi không quay về.

</details>

<details>
<summary><b>Câu 30:</b> Coverage 100% có nghĩa là không còn lỗi?</summary>

Không. Nó chỉ cho biết dòng nào đã chạy qua, không cho biết kết quả có được kiểm tra đúng.

</details>

---

| [« Bài 8: Cấu hình và profile](./08-configuration-and-profiles.md) | [Về đầu trang](#bài-9-kiểm-thử-tự-động-testing) | [Bài 10: Đăng nhập và phân quyền »](./10-security-and-jwt.md) |
| :--- | :---: | ---: |
