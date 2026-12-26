# Bài 3: Xử lý dữ liệu hàng loạt (Spring Batch)

> **Spring Boot · Nâng cao · Bài 3/6**
>
> Nhập một file 500 000 dòng điểm. Mỗi đêm tính học phí cho mọi học viên. Cuối tháng xuất hóa đơn. Những việc này chạy lâu, không có ai ngồi nhìn, và **hỏng giữa chừng** là ác mộng: đã làm tới đâu rồi, chạy lại có bị trùng không? Spring Batch sinh ra để trả lời hai câu đó.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu job, step, chunk
- [x] Nhập file CSV vào MySQL theo từng lô
- [x] Chạy lại đúng từ chỗ hỏng, không trùng, không sót
- [x] Bỏ qua dòng lỗi và ghi lại để xem sau
- [x] Hẹn giờ, nối nhiều bước, chạy song song

**Bản đồ bài học:**

```mermaid
mindmap
  root((Spring Batch))
    Các phần
      Job
      Step
      Chunk
      JobRepository
    Một step
      Reader
      Processor
      Writer
    Khi hỏng
      Chạy tiếp
      Bỏ qua
      Thử lại
    Vận hành
      Tham số
      Hẹn giờ
      Song song
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chạy job, rồi mở các bảng `BATCH_...` trong MySQL. Mọi điều Spring Batch biết đều nằm ở đó.
> 2. Khi dạy, cho lớp chuyển 50 cuốn sách sang bàn khác, mỗi chuyến 10 cuốn, và **ngắt ngang** ở chuyến thứ ba. Hỏi: làm sao biết tiếp tục từ đâu?
> 3. Cố ý làm hỏng ở giữa rồi chạy lại. Đó là lý do tồn tại của thư viện này.

> [!NOTE]
> **Kiến thức cần có trước:** [Transaction](../data/08-transactions-in-depth.md), [JdbcClient](../data/09-jdbc-client.md), [Tác vụ hẹn giờ](../basics/12-caching-async-and-scheduling.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 1 phần căn bản](../basics/01-overview.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-batch-jdbc` và driver MySQL. (Bản `spring-boot-starter-batch` không có `jdbc` chỉ nhớ tiến độ trong bộ nhớ, tắt là quên, không chạy tiếp được.)
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Spring Batch 6.1.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Một chunk chạy thế nào?](#1-một-chunk-chạy-thế-nào)
2. [Nhập điểm từ file CSV](#2-nhập-điểm-từ-file-csv)
3. [Chạy lại](#3-chạy-lại)
4. [Dòng lỗi: bỏ qua có giới hạn](#4-dòng-lỗi-bỏ-qua-có-giới-hạn)
5. [Nhiều bước, hẹn giờ, song song](#5-nhiều-bước-hẹn-giờ-song-song)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Thư viện chuyển nhà. Năm nghìn cuốn sách từ kho cũ sang kho mới, cách nhau ba con phố. Anh Khang nhận việc.

Anh không bê từng cuốn: năm nghìn chuyến đi về thì tới tết. Anh cũng không chất hết lên một xe: lật xe là mất tất. Anh dùng **xe đẩy hai mươi cuốn**. Xếp đủ hai mươi, đẩy đi, xếp lên kệ mới, rồi **ghi vào sổ**: "xong chuyến 37".

Chuyến 38 thì trời đổ mưa, đường ngập, anh về nhà. Sáng hôm sau, anh mở sổ: xong chuyến 37. Anh đi tiếp **chuyến 38**, không phải làm lại từ đầu, cũng không bỏ sót.

Có vài cuốn rách bìa, không xếp lên kệ được. Anh không dừng cả việc chuyển nhà vì một cuốn sách. Anh để chúng vào **thùng riêng**, ghi lại tên. Nhưng anh tự đặt giới hạn: quá mười cuốn rách thì chắc có chuyện gì sai, dừng lại hỏi.

![Xe đẩy hai mươi cuốn mỗi chuyến, cuốn sổ ghi xong chuyến 37, thùng riêng cho sách rách](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/03-story.png)

Đối chiếu sang Spring Batch:

- Cả việc chuyển nhà là một **job**.
- Một xe hai mươi cuốn là một **chunk**, cũng là **một transaction**.
- Cuốn sổ là **`JobRepository`**, nằm trong các bảng `BATCH_...`.
- Đi tiếp chuyến 38 là **restart**. Thùng sách rách là **skip**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Job** | Toàn bộ một việc, gồm nhiều bước | Chuyển nhà |
| **Step** | Một bước | Chuyển sách, rồi lau kệ |
| **Chunk** | Lô dữ liệu đi cùng một transaction | Một xe hai mươi cuốn |
| **ItemReader, Processor, Writer** | Đọc từng cái, xử lý từng cái, ghi cả lô | Lấy sách, lau bụi, xếp cả xe lên kệ |
| **JobRepository** | Nơi ghi tiến độ | Cuốn sổ |
| **JobParameters** | Tham số phân biệt các lần chạy | "Đợt chuyển ngày 26/12" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2 | Nhập được file CSV vào database |
| **Lần hai** | 3, 4 | Chạy lại từ chỗ hỏng, bỏ qua dòng lỗi |
| **Khi ôn phỏng vấn** | 5, 6 | Nhiều bước, hẹn giờ, chạy song song, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Một chunk chạy thế nào?

![Đọc từng dòng, xử lý từng dòng, ghi cả lô, rồi ghi sổ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/03-chunk.png)

Với chunk bằng 3:

```text
mở transaction
  đọc 1, đọc 2, đọc 3
  xử lý 1, xử lý 2, xử lý 3
  ghi cả [1, 2, 3] một lần
  ghi sổ: đã đọc 3 dòng
đóng transaction
```

Dữ liệu và **dòng ghi sổ** nằm trong cùng transaction. Vì vậy sổ không bao giờ nói sai: hoặc cả hai cùng có, hoặc cả hai cùng không.

---

## 2. Nhập điểm từ file CSV

```properties
# application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/demo
spring.datasource.username=app
spring.datasource.password=secret
spring.batch.jdbc.initialize-schema=always
spring.sql.init.mode=always
```

```sql
-- schema.sql
CREATE TABLE IF NOT EXISTS scores (student VARCHAR(50) PRIMARY KEY, score DECIMAL(4,1), passed BOOLEAN);
```

```csv
# scores.csv
An,9
Bình,4.5
Chi,8
Dũng,3
Hoa,7.5
Khang,6
Lan,10
```

```java
// ScoreRow.java
package com.example.demo;

import java.math.BigDecimal;

public record ScoreRow(String student, BigDecimal score) { }
```

```java
// ScoreResult.java
package com.example.demo;

import java.math.BigDecimal;

public record ScoreResult(String student, BigDecimal score, boolean passed) { }
```

```java
// ImportScoresJob.java
package com.example.demo;

import org.springframework.batch.core.job.Job;
import org.springframework.batch.core.job.builder.JobBuilder;
import org.springframework.batch.core.repository.JobRepository;
import org.springframework.batch.core.step.Step;
import org.springframework.batch.core.step.builder.StepBuilder;
import org.springframework.batch.infrastructure.item.ItemProcessor;
import org.springframework.batch.infrastructure.item.ItemReader;
import org.springframework.batch.infrastructure.item.ItemWriter;
import org.springframework.batch.infrastructure.item.database.JdbcBatchItemWriter;
import org.springframework.batch.infrastructure.item.database.builder.JdbcBatchItemWriterBuilder;
import org.springframework.batch.infrastructure.item.file.FlatFileItemReader;
import org.springframework.batch.infrastructure.item.file.builder.FlatFileItemReaderBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.ClassPathResource;

import java.math.BigDecimal;
import javax.sql.DataSource;

@Configuration
public class ImportScoresJob {

    @Bean
    FlatFileItemReader<ScoreRow> scoreReader() {
        return new FlatFileItemReaderBuilder<ScoreRow>().name("scoreReader")
                .resource(new ClassPathResource("scores.csv"))
                .delimited().names("student", "score")
                .targetType(ScoreRow.class)                                    // record cũng được
                .build();
    }

    @Bean
    ItemProcessor<ScoreRow, ScoreResult> scoreProcessor() {
        return row -> new ScoreResult(row.student(), row.score(), row.score().compareTo(BigDecimal.valueOf(5)) >= 0);
    }

    @Bean
    JdbcBatchItemWriter<ScoreResult> scoreWriter(DataSource dataSource) {
        return new JdbcBatchItemWriterBuilder<ScoreResult>().dataSource(dataSource)
                .sql("INSERT INTO scores(student, score, passed) VALUES (:student, :score, :passed)")
                .beanMapped().build();
    }

    @Bean
    Step importStep(JobRepository repository, ItemReader<ScoreRow> reader,
                    ItemProcessor<ScoreRow, ScoreResult> processor, ItemWriter<ScoreResult> writer) {
        return new StepBuilder("importStep", repository)
                .<ScoreRow, ScoreResult>chunk(3)
                .reader(reader).processor(processor).writer(writer)
                .build();
    }

    @Bean
    Job importScores(JobRepository repository, Step importStep) {
        return new JobBuilder("importScores", repository).start(importStep).build();
    }
}
```

```sql
SELECT * FROM scores
```

```text
+---------+-------+--------+
| student | score | passed |
+---------+-------+--------+
| An      |   9.0 |      1 |
| Bình    |   4.5 |      0 |
| Chi     |   8.0 |      1 |
| Dũng    |   3.0 |      0 |
| Hoa     |   7.5 |      1 |
| Khang   |   6.0 |      1 |
| Lan     |  10.0 |      1 |
+---------+-------+--------+
```

```sql
SELECT step_name, status, read_count, write_count, commit_count FROM BATCH_STEP_EXECUTION
```

```text
+------------+-----------+------------+-------------+--------------+
| step_name  | status    | read_count | write_count | commit_count |
+------------+-----------+------------+-------------+--------------+
| importStep | COMPLETED |          7 |           7 |            3 |
+------------+-----------+------------+-------------+--------------+
```

**Cửa sổ chạy ứng dụng in ra:**

```text
 INFO o.s.batch.core.step.AbstractStep : Executing step: [importStep]
 INFO o.s.batch.core.step.AbstractStep : Step: [importStep] executed in 35ms
```

Spring Boot thấy có bean `Job` thì tự chạy khi khởi động. Bảy dòng, chunk 3, nên có ba lần commit: 3, 3, 1 dòng.

`date=2026-12-26` là tham số đưa vào lúc chạy: `java -jar app.jar date=2026-12-26`.

---

## 3. Chạy lại

### 3.1. Đã xong thì không chạy lại

Chạy **đúng lệnh cũ** một lần nữa:

**Bị từ chối:**

```text
org.springframework.batch.core.launch.JobInstanceAlreadyCompleteException: A job instance already exists and is complete for identifying parameters={JobParameter{name='date', value=2026-12-26, type=class java.lang.String, identifying=true}}.  If you want to run this job again, change the parameters.
```

Tên job cộng với tham số tạo thành **một lần chạy duy nhất** (`JobInstance`). Đợt ngày 26/12 đã xong thì không cho chạy nữa. Nhờ vậy bấm nhầm hai lần không tính học phí hai lần. Ngày mai chạy với `date=2026-12-27` là một đợt khác.

### 3.2. Hỏng thì chạy tiếp từ chỗ hỏng

Giả sử tới dòng của Hoa thì phần xử lý gặp sự cố:

```java
// ImportScoresJob.java
package com.example.demo;

import org.springframework.batch.core.job.Job;
import org.springframework.batch.core.job.builder.JobBuilder;
import org.springframework.batch.core.repository.JobRepository;
import org.springframework.batch.core.step.Step;
import org.springframework.batch.core.step.builder.StepBuilder;
import org.springframework.batch.infrastructure.item.ItemProcessor;
import org.springframework.batch.infrastructure.item.ItemReader;
import org.springframework.batch.infrastructure.item.ItemWriter;
import org.springframework.batch.infrastructure.item.database.JdbcBatchItemWriter;
import org.springframework.batch.infrastructure.item.database.builder.JdbcBatchItemWriterBuilder;
import org.springframework.batch.infrastructure.item.file.FlatFileItemReader;
import org.springframework.batch.infrastructure.item.file.builder.FlatFileItemReaderBuilder;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.ClassPathResource;

import javax.sql.DataSource;

@Configuration
public class ImportScoresJob {

    @Bean
    FlatFileItemReader<ScoreRow> scoreReader() {
        return new FlatFileItemReaderBuilder<ScoreRow>().name("scoreReader").resource(new ClassPathResource("scores.csv"))
                .delimited().names("student", "score").targetType(ScoreRow.class).build();
    }

    @Bean
    ItemProcessor<ScoreRow, ScoreRow> scoreProcessor(@Value("${app.broken:false}") boolean broken) {
        return row -> {
            System.out.println("xử lý " + row.student());
            if (broken && row.student().equals("Hoa")) throw new IllegalStateException("mất kết nối");
            return row;
        };
    }

    @Bean
    JdbcBatchItemWriter<ScoreRow> scoreWriter(DataSource dataSource) {
        return new JdbcBatchItemWriterBuilder<ScoreRow>().dataSource(dataSource)
                .sql("INSERT INTO scores(student, score) VALUES (:student, :score)").beanMapped().build();
    }

    @Bean
    Step importStep(JobRepository repository, ItemReader<ScoreRow> reader,
                    ItemProcessor<ScoreRow, ScoreRow> processor, ItemWriter<ScoreRow> writer) {
        return new StepBuilder("importStep", repository).<ScoreRow, ScoreRow>chunk(3)
                .reader(reader).processor(processor).writer(writer).build();
    }

    @Bean
    Job importScores(JobRepository repository, Step importStep) {
        return new JobBuilder("importScores", repository).start(importStep).build();
    }
}
```

```sql
SELECT student FROM scores
```

```text
+---------+
| student |
+---------+
| An      |
| Bình    |
| Chi     |
+---------+
```

Lần chạy hỏng

```text
xử lý An
xử lý Bình
xử lý Chi
xử lý Dũng
xử lý Hoa
```

Chunk đầu (An, Bình, Chi) đã lưu. Chunk thứ hai hỏng ở Hoa nên **cả chunk bị hủy**, kể cả Dũng. Sửa sự cố, chạy lại **cùng tham số**:

```sql
SELECT GROUP_CONCAT(student) AS da_nhap FROM scores
```

```text
+--------------------------------+
| da_nhap                        |
+--------------------------------+
| An,Bình,Chi,Dũng,Hoa,Khang,Lan |
+--------------------------------+
```

```sql
SELECT step_execution_id AS lan, status, read_count, write_count FROM BATCH_STEP_EXECUTION
```

```text
+-----+-----------+------------+-------------+
| lan | status    | read_count | write_count |
+-----+-----------+------------+-------------+
|   1 | FAILED    |          6 |           3 |
|   2 | COMPLETED |          4 |           4 |
+-----+-----------+------------+-------------+
```

Chạy lại

```text
xử lý Dũng
xử lý Hoa
xử lý Khang
xử lý Lan
```

Lần hai bắt đầu từ **Dũng**. An, Bình, Chi không bị xử lý lại. Không một dòng code nào của bạn lo việc nhớ chỗ: `FlatFileItemReader` ghi số dòng đã đọc vào sổ sau mỗi chunk.

---

## 4. Dòng lỗi: bỏ qua có giới hạn

File người khác gửi luôn có vài dòng hỏng. Đừng để một dòng làm hỏng cả đêm:

```csv
# scores.csv
An,9
Bình,chín điểm
Chi,8
Dũng
Hoa,7.5
```

```java
// ImportScoresJob.java
package com.example.demo;

import org.springframework.batch.core.job.Job;
import org.springframework.batch.core.job.builder.JobBuilder;
import org.springframework.batch.core.listener.SkipListener;
import org.springframework.batch.core.repository.JobRepository;
import org.springframework.batch.core.step.Step;
import org.springframework.batch.core.step.builder.StepBuilder;
import org.springframework.batch.infrastructure.item.ItemReader;
import org.springframework.batch.infrastructure.item.file.FlatFileItemReader;
import org.springframework.batch.infrastructure.item.file.FlatFileParseException;
import org.springframework.batch.infrastructure.item.file.builder.FlatFileItemReaderBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.ClassPathResource;
import org.springframework.dao.TransientDataAccessException;

@Configuration
public class ImportScoresJob {

    @Bean
    FlatFileItemReader<ScoreRow> scoreReader() {
        return new FlatFileItemReaderBuilder<ScoreRow>().name("scoreReader").resource(new ClassPathResource("scores.csv"))
                .delimited().names("student", "score").targetType(ScoreRow.class).build();
    }

    @Bean
    Step importStep(JobRepository repository, ItemReader<ScoreRow> reader) {
        return new StepBuilder("importStep", repository).<ScoreRow, ScoreRow>chunk(3)
                .reader(reader)
                .writer(rows -> System.out.println("ghi " + rows.getItems()))
                .faultTolerant()
                .skip(FlatFileParseException.class).skipLimit(10)             // quá 10 dòng hỏng thì dừng cả job
                .retry(TransientDataAccessException.class).retryLimit(3)      // lỗi tạm thời: thử lại
                .skipListener(new SkipListener<ScoreRow, ScoreRow>() {
                    @Override
                    public void onSkipInRead(Throwable t) {
                        if (t instanceof FlatFileParseException e) {
                            System.out.println("bỏ dòng " + e.getLineNumber() + ": " + e.getInput());
                        }
                    }
                })
                .build();
    }

    @Bean
    Job importScores(JobRepository repository, Step importStep) {
        return new JobBuilder("importScores", repository).start(importStep).build();
    }
}
```

```sql
SELECT status, read_count, read_skip_count, write_count FROM BATCH_STEP_EXECUTION
```

```text
+-----------+------------+-----------------+-------------+
| status    | read_count | read_skip_count | write_count |
+-----------+------------+-----------------+-------------+
| COMPLETED |          3 |               2 |           3 |
+-----------+------------+-----------------+-------------+
```

**Cửa sổ chạy ứng dụng in ra:**

```text
bỏ dòng 2: Bình,chín điểm
ghi [ScoreRow[student=An, score=9], ScoreRow[student=Chi, score=8]]
bỏ dòng 4: Dũng
ghi [ScoreRow[student=Hoa, score=7.5]]
```

**Luôn đặt giới hạn.** File sai định dạng hoàn toàn mà bỏ qua hết thì job báo "thành công" với 0 dòng được nhập. Các dòng bị bỏ nên ghi vào một bảng hoặc file, gửi lại cho người đã đưa file.

---

## 5. Nhiều bước, hẹn giờ, song song

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Nối nhiều step

```java
return new JobBuilder("monthlyBilling", repository)
        .start(importUsage)
        .next(calculateFees)
            .on("FAILED").to(notifyAdmin)                 // hỏng thì báo
        .from(calculateFees).on("*").to(exportInvoices)   // còn lại thì xuất hóa đơn
        .end()
        .build();
```

Hỏng ở step 2, chạy lại thì step 1 **không** chạy nữa, vì sổ ghi nó đã `COMPLETED`.

Bước không phải kiểu đọc rồi ghi (xóa file tạm, gọi một API, chạy một câu SQL) thì dùng **tasklet**:

```java
new StepBuilder("cleanup", repository)
        .tasklet((contribution, context) -> { Files.deleteIfExists(tempFile); return RepeatStatus.FINISHED; })
        .build();
```

### 5.2. Hẹn giờ

Tắt chạy tự động bằng `spring.batch.job.enabled=false`, rồi tự gọi:

```java
@Scheduled(cron = "0 0 2 * * *")                          // 2 giờ sáng mỗi ngày
public void nightly() throws Exception {
    jobOperator.start(importScores, new JobParametersBuilder()
            .addLocalDate("date", LocalDate.now()).toJobParameters());
}
```

Chạy hai máy chủ thì cả hai cùng gọi. Vì cùng tên job và cùng tham số, máy thứ hai bị từ chối. Cuốn sổ chung lo giúp chuyện này.

### 5.3. Chạy nhanh hơn

| Cách | Làm gì | Lưu ý |
| :--- | :--- | :--- |
| Chỉnh chunk | 100 tới 1000 thường tốt hơn 10 | Lớn quá thì tốn bộ nhớ, hỏng thì làm lại nhiều |
| `rewriteBatchedStatements=true` trên URL MySQL | Gộp nhiều `INSERT` thành một | Gần như miễn phí, thử đầu tiên |
| `.taskExecutor(...)` trên step | Nhiều thread cùng xử lý | Phần xử lý phải an toàn đa luồng |
| Partition | Chia dữ liệu theo khoảng, mỗi khoảng một step con | Nhanh nhất, phức tạp nhất |

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Khác gì `@Scheduled` cộng với một vòng lặp?

Với vài trăm dòng, vòng lặp là đủ. Spring Batch đáng dùng khi cần ít nhất một trong các thứ: chạy tiếp từ chỗ hỏng, thống kê đã đọc, ghi, bỏ bao nhiêu, dữ liệu lớn hơn bộ nhớ, chống chạy trùng.

### 6.2. Đọc từ database thì dùng reader nào?

`JdbcCursorItemReader` giữ một con trỏ mở, nhanh, đơn giản. `JdbcPagingItemReader` hỏi từng trang, chịu được chạy nhiều thread. Câu truy vấn **phải có `ORDER BY`** theo cột không trùng, nếu không khi chạy tiếp có thể đọc sót hoặc trùng.

### 6.3. `@StepScope` để làm gì?

Để đọc được tham số của lần chạy. Bean thường được tạo lúc khởi động, khi chưa có tham số nào:

```java
@Bean @StepScope
FlatFileItemReader<ScoreRow> scoreReader(@Value("#{jobParameters['file']}") String file) { ... }
```

### 6.4. Processor trả về `null` thì sao?

Dòng đó bị **lọc bỏ**, không tới writer, và được đếm vào `filter_count`. Đây là cách lọc dữ liệu chính thức.

### 6.5. Có cần giữ các bảng `BATCH_...` mãi không?

Không. Xóa dần những lần chạy cũ hơn vài tháng. Nhưng xóa rồi thì đợt đó chạy lại được, cẩn thận với việc tính tiền.

---

## 7. Đoán kết quả

### 7.1. Đã lưu bao nhiêu dòng?

1000 dòng, chunk 100. Dòng 250 làm writer ném lỗi, không cấu hình bỏ qua.

<details>
<summary><b>Xem đáp án</b></summary>

**200 dòng.** Hai chunk đầu đã commit. Chunk thứ ba (201 tới 300) bị hủy trọn vẹn. Chạy lại cùng tham số thì bắt đầu từ dòng 201.

</details>

### 7.2. Có chạy không?

Job hẹn 2 giờ sáng mỗi ngày, được gọi với `new JobParameters()` rỗng. Hôm đầu chạy tốt. Hôm sau?

<details>
<summary><b>Xem đáp án</b></summary>

**Không chạy.** Cùng tên job, cùng tham số (rỗng) thì là cùng một `JobInstance`, và nó đã xong. Thêm ngày vào tham số.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Table 'BATCH_JOB_INSTANCE' doesn't exist` | Chưa tạo bảng của Spring Batch | `spring.batch.jdbc.initialize-schema=always`, hoặc chép file schema vào Flyway |
| `JobInstanceAlreadyCompleteException` | Chạy lại với tham số cũ | Đổi tham số, ví dụ thêm ngày |
| Tham số `jobParameters` là `null` | Thiếu `@StepScope` | Thêm `@StepScope` |
| Job tự chạy khi mở ứng dụng web | Spring Boot tự chạy mọi `Job` | `spring.batch.job.enabled=false` |
| Có hai job, báo phải chỉ rõ tên | Boot không biết chạy job nào | `spring.batch.job.name=importScores` |
| Chạy tiếp bị trùng dòng | Câu đọc thiếu `ORDER BY` ổn định | Sắp theo khóa chính |

---

## 9. Tóm tắt nhanh

- Job gồm nhiều step. Step kiểu chunk: đọc từng cái, xử lý từng cái, ghi cả lô.
- Mỗi chunk là **một transaction**, gồm cả dòng ghi tiến độ.
- Hỏng thì chạy lại cùng tham số, tự tiếp từ chunk hỏng.
- Xong rồi thì cùng tham số không chạy nữa. Thêm ngày để có đợt mới.
- `faultTolerant().skip(...).skipLimit(...)`: bỏ dòng hỏng, luôn có giới hạn.
- Tối ưu: chunk hợp lý, `rewriteBatchedStatements`, rồi mới tới đa luồng.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Đếm

2 350 dòng, chunk 500, không lỗi. Có bao nhiêu lần gọi `read`, `process`, `write`?

<details>
<summary><b>Xem đáp án</b></summary>

`read`: 2 351 lần, lần cuối trả về `null` báo hết. `process`: 2 350 lần. `write`: **5** lần (500, 500, 500, 500, 350).

</details>

### 10.2. Vừa: Lọc và xuất file

Đọc bảng `scores`, bỏ người dưới 5 điểm, xuất ra file `passed.csv` xếp theo tên.

<details>
<summary><b>Gợi ý</b></summary>

`JdbcCursorItemReader`, processor trả `null` để lọc, `FlatFileItemWriter`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
-- schema.sql
CREATE TABLE scores (student VARCHAR(50) PRIMARY KEY, score DECIMAL(4,1));
INSERT INTO scores VALUES ('An', 9), ('Bình', 4.5), ('Chi', 8);
```

```java
// ScoreRow.java
package com.example.demo;

import java.math.BigDecimal;

public record ScoreRow(String student, BigDecimal score) { }
```

```java
// ExportJob.java
package com.example.demo;

import org.springframework.batch.core.job.Job;
import org.springframework.batch.core.job.builder.JobBuilder;
import org.springframework.batch.core.repository.JobRepository;
import org.springframework.batch.core.step.Step;
import org.springframework.batch.core.step.builder.StepBuilder;
import org.springframework.batch.infrastructure.item.database.builder.JdbcCursorItemReaderBuilder;
import org.springframework.batch.infrastructure.item.file.builder.FlatFileItemWriterBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.FileSystemResource;

import java.math.BigDecimal;
import javax.sql.DataSource;

@Configuration
public class ExportJob {

    @Bean
    Step exportStep(JobRepository repository, DataSource dataSource) {
        return new StepBuilder("exportStep", repository).<ScoreRow, ScoreRow>chunk(100)
                .reader(new JdbcCursorItemReaderBuilder<ScoreRow>().name("reader").dataSource(dataSource)
                        .sql("SELECT student, score FROM scores ORDER BY student")
                        .dataRowMapper(ScoreRow.class).build())
                .processor(row -> row.score().compareTo(BigDecimal.valueOf(5)) >= 0 ? row : null)
                .writer(new FlatFileItemWriterBuilder<ScoreRow>().name("writer")
                        .resource(new FileSystemResource("passed.csv"))
                        .delimited().names("student", "score").build())
                .build();
    }

    @Bean
    Job export(JobRepository repository, Step exportStep) {
        return new JobBuilder("export", repository).start(exportStep).build();
    }
}
```

```console
$ cat passed.csv
An,9.0
Chi,8.0
```

```sql
SELECT read_count, filter_count, write_count FROM BATCH_STEP_EXECUTION
```

```text
+------------+--------------+-------------+
| read_count | filter_count | write_count |
+------------+--------------+-------------+
|          3 |            1 |           2 |
+------------+--------------+-------------+
```

Lọc bằng `WHERE score >= 5` trong SQL thì nhanh hơn. Processor dùng khi điều kiện lọc phức tạp, cần code Java.

</details>

### 10.3. Khó: Hóa đơn cuối tháng

Mỗi tháng tạo hóa đơn cho 200 000 học viên và gửi email. Máy chủ email giới hạn 100 thư mỗi giây, đôi khi lỗi. Thiết kế job sao cho không ai nhận hai email, không ai bị bỏ sót.

<details>
<summary><b>Gợi ý</b></summary>

Tạo hóa đơn và gửi email là hai việc có cách hỏng khác nhau. Đừng để chung một step.

</details>

<details>
<summary><b>Lời giải</b></summary>

1. **Step 1, tạo hóa đơn**: đọc học viên theo khóa chính, ghi bảng `invoices` với ràng buộc `UNIQUE (student_id, month)` và `email_status = 'PENDING'`. Chạy lại bao nhiêu lần cũng không trùng.
2. **Step 2, đưa vào hàng đợi**: đọc hóa đơn `PENDING`, gửi tin vào [RabbitMQ](./01-rabbitmq.md), đổi thành `QUEUED`.
3. **Bên ngoài job**: consumer lấy từng tin, giới hạn 100 thư mỗi giây, gửi, đổi thành `SENT`. Lỗi thì tự thử lại, quá số lần thì vào dead letter.

Tham số job là `month=2026-12`, nên bấm nhầm hai lần không sao. Email gửi trong transaction thì không rollback được, vì vậy tách nó ra khỏi chunk ghi database.

</details>

---

## 11. Câu hỏi ôn tập

### Các phần

<details>
<summary><b>Câu 1:</b> Spring Batch hợp với loại việc nào?</summary>

Xử lý lượng dữ liệu lớn, chạy lâu, không có người chờ: nhập file, tính cước, xuất báo cáo.

</details>

<details>
<summary><b>Câu 2:</b> Job và step liên quan thế nào?</summary>

Job gồm một hay nhiều step chạy theo thứ tự hoặc theo điều kiện.

</details>

<details>
<summary><b>Câu 3:</b> Ba phần của một step kiểu chunk?</summary>

Reader đọc từng cái, processor xử lý từng cái, writer ghi cả lô.

</details>

<details>
<summary><b>Câu 4:</b> Chunk là gì?</summary>

Số phần tử được ghi cùng nhau trong một transaction.

</details>

<details>
<summary><b>Câu 5:</b> <code>JobRepository</code> lưu gì?</summary>

Các lần chạy, trạng thái, số dòng đã đọc, ghi, bỏ qua, và vị trí để chạy tiếp.

</details>

<details>
<summary><b>Câu 6:</b> Tasklet dùng khi nào?</summary>

Bước không phải kiểu đọc rồi ghi, như xóa file hay chạy một câu SQL.

</details>

### Transaction và chạy lại

<details>
<summary><b>Câu 7:</b> Dữ liệu và tiến độ được ghi thế nào để không lệch nhau?</summary>

Trong cùng một transaction.

</details>

<details>
<summary><b>Câu 8:</b> Lỗi ở phần tử thứ hai của chunk thì chunk đó ra sao?</summary>

Hủy toàn bộ chunk.

</details>

<details>
<summary><b>Câu 9:</b> Muốn chạy tiếp từ chỗ hỏng thì phải làm gì?</summary>

Chạy lại cùng job với đúng tham số cũ.

</details>

<details>
<summary><b>Câu 10:</b> <code>JobInstance</code> được xác định bởi gì?</summary>

Tên job và các tham số.

</details>

<details>
<summary><b>Câu 11:</b> Chạy lại job đã hoàn thành với cùng tham số thì sao?</summary>

Bị từ chối với `JobInstanceAlreadyCompleteException`.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao job mỗi đêm nên có tham số ngày?</summary>

Để mỗi đêm là một lần chạy khác, và cùng một ngày không chạy hai lần.

</details>

<details>
<summary><b>Câu 13:</b> Step 1 đã xong, step 2 hỏng. Chạy lại thì step 1 có chạy không?</summary>

Không, vì đã `COMPLETED`.

</details>

<details>
<summary><b>Câu 14:</b> Câu SQL của reader vì sao cần <code>ORDER BY</code>?</summary>

Để thứ tự ổn định, chạy tiếp không sót và không trùng.

</details>

### Lỗi

<details>
<summary><b>Câu 15:</b> Bỏ qua dòng hỏng cấu hình thế nào?</summary>

`faultTolerant().skip(LoạiLỗi.class).skipLimit(n)`.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao phải có <code>skipLimit</code>?</summary>

Tránh file hỏng hoàn toàn mà job vẫn báo thành công.

</details>

<details>
<summary><b>Câu 17:</b> Biết dòng nào bị bỏ bằng cách nào?</summary>

`SkipListener`, ghi lại dòng và lý do.

</details>

<details>
<summary><b>Câu 18:</b> Skip và retry dùng cho loại lỗi nào?</summary>

Skip cho lỗi dữ liệu, retry cho lỗi tạm thời như mất kết nối.

</details>

<details>
<summary><b>Câu 19:</b> Processor trả về <code>null</code> nghĩa là gì?</summary>

Lọc bỏ phần tử đó, không ghi.

</details>

### Spring Boot

<details>
<summary><b>Câu 20:</b> Vì sao job tự chạy khi mở ứng dụng, tắt thế nào?</summary>

Boot tự chạy các bean `Job`. Đặt `spring.batch.job.enabled=false`.

</details>

<details>
<summary><b>Câu 21:</b> Tạo các bảng <code>BATCH_...</code> bằng cách nào?</summary>

`spring.batch.jdbc.initialize-schema=always`, hoặc Flyway cho dự án thật.

</details>

<details>
<summary><b>Câu 22:</b> <code>spring-boot-starter-batch</code> và <code>spring-boot-starter-batch-jdbc</code> khác nhau gì?</summary>

Bản `jdbc` lưu tiến độ vào database, chạy tiếp được. Bản kia chỉ nhớ trong bộ nhớ.

</details>

<details>
<summary><b>Câu 23:</b> <code>@StepScope</code> để làm gì?</summary>

Tạo bean lúc step chạy, nhờ đó đọc được `jobParameters`.

</details>

<details>
<summary><b>Câu 24:</b> Gọi job từ code bằng gì?</summary>

`JobOperator.start(job, tham số)`.

</details>

### Tốc độ

<details>
<summary><b>Câu 25:</b> Chunk quá nhỏ hoặc quá lớn thì sao?</summary>

Nhỏ thì nhiều transaction, chậm. Lớn thì tốn bộ nhớ, hỏng phải làm lại nhiều.

</details>

<details>
<summary><b>Câu 26:</b> Tối ưu ghi MySQL nào nên thử đầu tiên?</summary>

`rewriteBatchedStatements=true` trên URL kết nối.

</details>

<details>
<summary><b>Câu 27:</b> Partition là gì?</summary>

Chia dữ liệu thành khoảng, mỗi khoảng do một step con xử lý song song.

</details>

<details>
<summary><b>Câu 28:</b> Hai máy chủ cùng hẹn giờ chạy một job thì sao?</summary>

Cùng tham số nên chỉ một máy chạy được, máy kia bị từ chối.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào chỉ cần <code>@Scheduled</code> và vòng lặp?</summary>

Dữ liệu ít, chạy nhanh, hỏng thì chạy lại từ đầu cũng không sao.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao không nên gửi email trong chunk ghi database?</summary>

Email không rollback được. Chunk hỏng rồi chạy lại thì người nhận bị gửi hai lần.

</details>

---

| [« Bài 2: Kafka](./02-kafka.md) | [Về đầu trang](#bài-3-xử-lý-dữ-liệu-hàng-loạt-spring-batch) | [Bài 4: Microservices »](./04-microservices.md) |
| :--- | :---: | ---: |
