# Bài 1: Từ lời kể của khách tới bản vẽ (Entity-Relationship Model)

> **Database · Thiết kế · Bài 1/6**
>
> Khách nói mười phút về trung tâm của họ. Bạn mở máy gõ luôn `CREATE TABLE`. Ba tuần sau: "À, một học viên học được nhiều lớp nhé, chị quên nói". Sửa một dòng trên giấy mất một phút. Sửa trong database đã có dữ liệu mất cả tuần. Bài này dạy vẽ trước khi xây.

**Sau bài này bạn sẽ nắm được:**

- [x] Tìm thực thể, thuộc tính, quan hệ trong một đoạn mô tả
- [x] Phân biệt một một, một nhiều, nhiều nhiều bằng hai câu hỏi
- [x] Vẽ sơ đồ ER bằng ký hiệu chân chim
- [x] Biết hỏi khách những câu nào trước khi vẽ
- [x] Tự kiểm tra bản vẽ bằng cách cho dữ liệu đi qua

**Bản đồ bài học:**

```mermaid
mindmap
  root((Mô hình ER))
    Thực thể
      Danh từ
      Có định danh
    Thuộc tính
      Đơn và ghép
      Tính ra được
    Quan hệ
      Một một
      Một nhiều
      Nhiều nhiều
      Bắt buộc hay không
    Kiểm tra
      Hỏi lại khách
      Cho dữ liệu đi qua
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Vẽ bằng **bút chì và giấy**. Vẽ bằng phần mềm thì bạn sẽ lo canh cho đẹp thay vì nghĩ.
> 2. Khi dạy, một bạn đóng vai khách kể chuyện quán mình, cả lớp chỉ được hỏi câu "một ... có mấy ...?". Mười phút là ra sơ đồ.
> 3. Với mỗi đường nối, đọc to **cả hai chiều**. Đọc nghe vô lý là vẽ sai.

> [!NOTE]
> **Kiến thức cần có trước:** biết bảng, khóa chính, khóa ngoại là gì ([bài SQL 1](../sql/01-fundamentals.md), [bài 2](../sql/02-data-manipulation.md)).
>
> Bài này gần như không có code. Các sơ đồ vẽ bằng Mermaid, GitHub hiện được trực tiếp, bạn có thể chép mã để sửa.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Tìm thực thể và thuộc tính](#1-tìm-thực-thể-và-thuộc-tính)
2. [Quan hệ: hỏi hai câu](#2-quan-hệ-hỏi-hai-câu)
3. [Những câu phải hỏi khách](#3-những-câu-phải-hỏi-khách)
4. [Vẽ sơ đồ](#4-vẽ-sơ-đồ)
5. [Tự kiểm tra bản vẽ](#5-tự-kiểm-tra-bản-vẽ)
6. [Những trường hợp hay làm khó](#6-những-trường-hợp-hay-làm-khó)
7. [Đoán xem](#7-đoán-xem)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Chú Tư muốn xây nhà. Ông thợ thứ nhất nghe xong gật đầu, hôm sau chở gạch tới xây luôn. Tường lên hai mét, cô Tư ghé qua: "Ủa, bếp đâu?". Đập.

Ông thợ thứ hai ngồi uống trà với cả nhà một buổi. Ông không hỏi "chú muốn mấy viên gạch". Ông hỏi: "Nhà mấy người? Bà nội có leo cầu thang được không? Có nuôi chó không? Xe máy mấy chiếc?" Rồi ông vẽ ra **giấy**. Cô Tư nhìn: "Cửa bếp mở ngược rồi". Ông tẩy, vẽ lại. Mười giây.

Nhà của ông thợ thứ hai xong trước, dù ông bắt đầu sau một tuần.

Bản vẽ không có gạch, không có xi măng. Nó chỉ có **phòng nào, thông với phòng nào, cửa mở về đâu**. Nhưng mọi sai lầm đắt tiền đều được phát hiện ở đó.

![Xây luôn rồi đập, và vẽ trước rồi tẩy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/01-story.png)

Đối chiếu sang database:

- Bản vẽ là **sơ đồ ER**. Phòng là **thực thể**, cửa thông là **quan hệ**.
- Những câu hỏi lúc uống trà là bước **phân tích yêu cầu**.
- Xây là `CREATE TABLE`, học ở [bài 2](./02-relational-mapping.md).

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Entity (thực thể)** | Một loại đối tượng cần lưu | Phòng khách, phòng ngủ |
| **Attribute (thuộc tính)** | Một thông tin của thực thể | Diện tích, màu tường |
| **Relationship (quan hệ)** | Thực thể này liên quan tới thực thể kia thế nào | Cửa thông hai phòng |
| **Cardinality** | Một bên ứng với bao nhiêu bên kia | Một phòng có mấy cửa |
| **ERD** | Sơ đồ thực thể và quan hệ | Bản vẽ |
| **Weak entity (thực thể yếu)** | Không tồn tại được nếu thiếu thực thể khác | Cái cửa sổ, không có tường thì vô nghĩa |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Tìm được thực thể, quan hệ từ lời kể |
| **Lần hai** | 4, 5 | Vẽ sơ đồ, tự kiểm tra |
| **Khi ôn phỏng vấn** | 6 | Những trường hợp khó: tự nối, ba ngôi, lịch sử |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Tìm thực thể và thuộc tính

Lời kể của cô chủ trung tâm Sao Mai:

> *"Bên cô có nhiều **khóa học**, như Toán 9, IELTS. Mỗi khóa mở nhiều **lớp**, lớp có lịch học, có một **giáo viên** đứng lớp. **Học viên** đăng ký vào lớp, đóng tiền, cuối khóa có điểm. Cô cần biết số điện thoại của phụ huynh."*

**Gạch chân danh từ**, rồi hỏi từng cái ba câu:

| Câu hỏi | Nếu có |
| :--- | :--- |
| Có **nhiều cái** như vậy không? | Có thể là thực thể |
| Cần **phân biệt** cái này với cái kia không? | Thực thể, có định danh |
| Có **thông tin riêng** cần lưu không? | Thực thể. Không thì chỉ là thuộc tính |

| Danh từ | Kết luận | Vì sao |
| :--- | :--- | :--- |
| Khóa học, lớp, giáo viên, học viên | Thực thể | Nhiều cái, cần phân biệt, có thông tin riêng |
| Số điện thoại phụ huynh | Thuộc tính của học viên | Chỉ là một giá trị. Nhưng xem mục 3 |
| Trung tâm Sao Mai | **Không lưu** | Chỉ có một. Mai sau có nhiều chi nhánh thì mới thành thực thể |
| Tiền, điểm | Chưa rõ thuộc về ai | Của **việc đăng ký**, xem mục 2.3 |

**Khóa học và lớp là hai thứ khác nhau.** "IELTS" là khóa học, "IELTS tối thứ 2, 4, 6 cô Hoa dạy" là lớp. Lẫn hai thứ này là lỗi kinh điển, giống lẫn **đầu sách** với **từng cuốn** trong thư viện, **chuyến bay** VN123 với chuyến bay VN123 **ngày 5 tháng 6**.

Vài loại thuộc tính:

| Loại | Ví dụ | Xử lý |
| :--- | :--- | :--- |
| Ghép | Địa chỉ: đường, phường, thành phố | Tách ra nếu cần lọc theo từng phần |
| Nhiều giá trị | Nhiều số điện thoại | Thường thành một thực thể riêng |
| Tính ra được | Tuổi, tổng tiền | Lưu gốc (ngày sinh), không lưu kết quả |

---

## 2. Quan hệ: hỏi hai câu

Với mỗi cặp thực thể, hỏi **hai chiều**:

1. **Một** A có thể có **mấy** B?
2. **Một** B có thể có **mấy** A?

### 2.1. Một nhiều (1:N)

"Một khóa có mấy lớp?" Nhiều. "Một lớp thuộc mấy khóa?" Một. Đây là loại gặp nhiều nhất.

### 2.2. Một một (1:1)

"Một học viên có mấy hồ sơ sức khỏe?" Một. "Một hồ sơ thuộc mấy học viên?" Một. Khá hiếm. Trước khi chấp nhận, hỏi: sao không gộp chung? Lý do hợp lệ: dữ liệu nhạy cảm, hoặc chỉ ít người có.

### 2.3. Nhiều nhiều (N:N)

"Một học viên học mấy lớp?" Nhiều. "Một lớp có mấy học viên?" Nhiều.

Giờ thì biết tiền và điểm thuộc về đâu: không phải của học viên (An học hai lớp, điểm khác nhau), không phải của lớp (mỗi người một điểm). Chúng thuộc về **việc An học lớp đó**. Quan hệ có thông tin riêng thì trở thành một thực thể: **đăng ký** (enrollment).

![Hỏi hai chiều để biết loại quan hệ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/01-cardinality.png)

### 2.4. Bắt buộc hay không?

Ngoài "nhiều nhất mấy", còn phải hỏi "**ít nhất** mấy":

- Lớp có thể **chưa có** giáo viên lúc mới mở không? Có: tối thiểu 0.
- Đăng ký có thể thiếu học viên không? Không: tối thiểu 1.

Câu trả lời quyết định cột khóa ngoại sau này có được `NULL` hay không.

---

## 3. Những câu phải hỏi khách

Khách nói **trường hợp bình thường**. Việc của bạn là moi ra **trường hợp lạ**. Bộ câu hỏi dùng được cho mọi dự án:

| Hỏi | Ví dụ ở Sao Mai | Câu trả lời làm thay đổi gì |
| :--- | :--- | :--- |
| Có bao giờ **hai** không? | Một lớp có khi nào hai giáo viên? | "Có, có trợ giảng" thì 1:N thành N:N |
| Có thay đổi theo **thời gian** không? | Học phí khóa học có tăng không? | Phải giữ giá **lúc đăng ký** |
| Cần xem lại **quá khứ** không? | Học viên chuyển lớp thì có cần biết lớp cũ? | Không sửa đè, thêm dòng mới |
| Hai cái có thể **trùng tên** không? | Hai bạn cùng tên Nguyễn Văn An? | Tên không làm định danh được |
| **Xóa** thì chuyện gì xảy ra? | Giáo viên nghỉ việc, lớp cũ thì sao? | Đánh dấu nghỉ, không xóa |
| Có khi nào **chưa biết** không? | Đăng ký khi chưa xếp lớp? | Cho phép để trống |

Cô chủ trả lời: "Số điện thoại phụ huynh? À, hai chị em ruột cùng học thì chung một mẹ. Có bé thì cả ba lẫn mẹ đều muốn nhận tin." Vậy là **phụ huynh** cũng thành thực thể, quan hệ nhiều nhiều với học viên.

> **Ghi lại câu trả lời.** Ba tháng sau, câu "sao hồi đó em làm vậy?" sẽ được hỏi.

---

## 4. Vẽ sơ đồ

Ký hiệu chân chim (crow's foot), phổ biến nhất hiện nay:

| Ký hiệu ở đầu đường nối | Đọc là |
| :--- | :--- |
| `\|\|` | Đúng một |
| `\|o` | Không hoặc một |
| `\|{` | Một hoặc nhiều |
| `o{` | Không hoặc nhiều |

```mermaid
erDiagram
    COURSE ||--o{ "CLASS" : "mở"
    TEACHER |o--o{ "CLASS" : "đứng lớp"
    "CLASS" ||--o{ ENROLLMENT : "có"
    STUDENT ||--o{ ENROLLMENT : "đăng ký"
    PARENT ||--o{ GUARDIANSHIP : "là phụ huynh"
    STUDENT ||--o{ GUARDIANSHIP : "được giám hộ"

    COURSE {
        int id PK
        string title
        int fee
    }
    "CLASS" {
        int id PK
        int course_id FK
        int teacher_id FK
        date start_date
        string schedule
    }
    ENROLLMENT {
        int id PK
        int student_id FK
        int class_id FK
        int fee_paid
        decimal score
    }
    STUDENT {
        int id PK
        string full_name
        date birthday
    }
    PARENT {
        int id PK
        string phone
    }
```

Đọc đường nối `TEACHER |o--o{ CLASS`: một lớp có **không hoặc một** giáo viên, một giáo viên đứng **không hoặc nhiều** lớp. Ký hiệu cạnh một thực thể cho biết **số lượng của thực thể đó**.

Công cụ vẽ: giấy trước, sau đó [Mermaid](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) trong file Markdown (đi cùng code trong Git), hoặc draw.io, dbdiagram.io. MySQL Workbench vẽ ngược được từ database có sẵn (Database, Reverse Engineer).

---

## 5. Tự kiểm tra bản vẽ

**Cách 1: cho dữ liệu thật đi qua.** Lấy ba câu chuyện cụ thể và thử ghi vào:

- "An và em gái Chi cùng mẹ, An học Toán 9 và IELTS." Ghi được không? Có lặp gì không?
- "Lớp IELTS tối 2-4-6 đổi từ cô Hoa sang thầy Nam giữa khóa." Ghi được không?
- "Học phí tăng từ tháng 7, người đăng ký tháng 6 vẫn giá cũ." Ghi được không?

Câu thứ hai lộ ra chỗ thiếu: `teacher_id` nằm trong `CLASS` thì đổi là mất dấu cô Hoa. Nếu cô chủ cần trả lương theo từng buổi, phải thêm thực thể **phân công** có ngày bắt đầu, ngày kết thúc.

**Cách 2: thử trả lời các màn hình.** Lấy từng màn hình trong bản phác giao diện, hỏi: mỗi con số trên đây lấy từ đâu?

**Cách 3: đọc to hai chiều** cho khách nghe, bằng lời thường. Khách không đọc được sơ đồ, nhưng nghe được câu "một học viên có thể học nhiều lớp cùng lúc, đúng không cô?".

![Ba câu chuyện đi qua bản vẽ, một câu bị kẹt](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/01-check.png)

---

## 6. Những trường hợp hay làm khó

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Thực thể nối với chính nó

Nhân viên có quản lý, mà quản lý cũng là nhân viên. Bình luận trả lời bình luận. Một thực thể, một đường nối vòng về chính nó. Hỏi như thường: một nhân viên có mấy quản lý (0 hoặc 1), một quản lý có mấy nhân viên (nhiều).

### 6.2. Quan hệ ba bên

"Thầy Nam dạy môn Toán cho lớp 9A." Ba thực thể cùng tham gia **một** sự việc. Đừng tách thành ba quan hệ hai bên: biết thầy Nam dạy Toán, thầy Nam dạy 9A, 9A học Toán vẫn **không** suy ra được thầy Nam dạy Toán cho 9A (có thể thầy dạy Lý ở 9A, còn Toán 9A do cô khác dạy). Tạo thực thể **phân công** nối tới cả ba.

### 6.3. Thực thể yếu

Dòng chi tiết trong đơn hàng không có nghĩa nếu tách khỏi đơn. Phòng "số 5" chỉ có nghĩa khi biết **tòa nào**. Những thực thể này sống chết theo thực thể chủ.

### 6.4. Loại cha, loại con

Khách cá nhân và khách doanh nghiệp: phần chung (tên, điện thoại) và phần riêng (ngày sinh, mã số thuế). Có ba cách đưa vào bảng, xem [bài 2, mục 6](./02-relational-mapping.md#6-loại-cha-loại-con).

### 6.5. Vẽ tới mức nào thì dừng?

Ba tầng: **khái niệm** (chỉ tên thực thể và quan hệ, nói chuyện với khách), **logic** (thêm thuộc tính, khóa), **vật lý** (kiểu dữ liệu, index, tên thật). Đừng cho khách xem tầng ba.

---

## 7. Đoán xem

### 7.1. Loại gì?

"Mỗi công dân có một căn cước. Mỗi căn cước thuộc một người." Vẽ 1:1?

<details>
<summary><b>Xem đáp án</b></summary>

Hỏi thêm về **thời gian**: mất rồi làm lại, đổi thẻ khi đủ 25 tuổi. Một người có **nhiều** căn cước qua các năm, chỉ một cái còn hiệu lực. Nếu cần xem lại lịch sử thì là 1:N.

</details>

### 7.2. Có mấy thực thể?

"Thư viện có sách, mỗi đầu sách có nhiều cuốn. Bạn đọc mượn sách, tối đa 14 ngày."

<details>
<summary><b>Xem đáp án</b></summary>

Bốn: **đầu sách** (tên, tác giả), **cuốn sách** (mã dán trên bìa, tình trạng), **bạn đọc**, **lượt mượn** (ngày mượn, hạn trả, ngày trả). Bạn đọc mượn một **cuốn** cụ thể, không mượn đầu sách.

</details>

---

## 8. Lỗi thường gặp

| Lỗi | Hậu quả | Cách tránh |
| :--- | :--- | :--- |
| Lẫn loại với cái cụ thể (khóa và lớp, đầu sách và cuốn) | Không ghi được hai lớp cùng khóa | Hỏi "có thể có hai cái giống hệt tên không?" |
| Bỏ qua thông tin của quan hệ | Không biết để điểm, để giá ở đâu | N:N luôn hỏi "có gì cần ghi về việc này không?" |
| Chỉ hỏi một chiều | Vẽ 1:N trong khi là N:N | Luôn hỏi cả hai chiều |
| Quên thời gian | Mất lịch sử, sai báo cáo cũ | Hỏi "có đổi không, có cần xem lại không?" |
| Lưu thứ tính ra được | Hai con số cãi nhau | Lưu gốc, tính khi cần |
| Mỗi màn hình một thực thể | Cùng một thứ lưu nhiều nơi | Thực thể theo **nghiệp vụ**, không theo giao diện |

---

## 9. Tóm tắt nhanh

- Danh từ có nhiều cái, cần phân biệt, có thông tin riêng là **thực thể**.
- Hỏi hai chiều "một A có mấy B" để biết loại quan hệ. Hỏi thêm "ít nhất mấy".
- N:N có thông tin riêng thì thành một thực thể ở giữa.
- Hỏi về **ngoại lệ** và **thời gian**: hai cái? thay đổi? xem lại? xóa?
- Kiểm tra bằng ba câu chuyện cụ thể trước khi gõ `CREATE TABLE`.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Quán cà phê

"Quán có nhiều bàn. Khách ngồi bàn, gọi nhiều món. Mỗi món có giá, thỉnh thoảng đổi giá. Tính tiền theo từng lượt khách." Liệt kê thực thể và quan hệ.

<details>
<summary><b>Lời giải</b></summary>

- **Bàn** (số bàn, số ghế)
- **Món** (tên, giá hiện tại)
- **Hóa đơn** (bàn nào, giờ vào, giờ thanh toán): một bàn có nhiều hóa đơn theo thời gian
- **Dòng hóa đơn** (hóa đơn nào, món nào, số lượng, **giá lúc gọi**): nối N:N giữa hóa đơn và món

Khách không để lại tên nên không cần thực thể khách. Giá phải chép vào dòng hóa đơn vì giá món có đổi.

</details>

### 10.2. Vừa: Đặt vé xem phim

Vẽ sơ đồ cho: rạp có nhiều phòng, phòng có nhiều ghế, phim chiếu nhiều suất, khách đặt nhiều ghế trong một suất, một ghế trong một suất chỉ bán một lần.

<details>
<summary><b>Gợi ý</b></summary>

"Ghế A5" của phòng 1 dùng lại cho mọi suất. Cái được bán là gì?

</details>

<details>
<summary><b>Lời giải</b></summary>

```mermaid
erDiagram
    CINEMA ||--|{ ROOM : "có"
    ROOM ||--|{ SEAT : "có"
    MOVIE ||--o{ SHOWTIME : "chiếu"
    ROOM ||--o{ SHOWTIME : "tại"
    CUSTOMER ||--o{ BOOKING : "đặt"
    SHOWTIME ||--o{ TICKET : "bán"
    SEAT ||--o{ TICKET : "cho ghế"
    BOOKING ||--|{ TICKET : "gồm"
```

Cái được bán là **vé**: một ghế trong một suất. Luật "bán một lần" là cặp (suất, ghế) không trùng, sẽ thành `UNIQUE` ở bài sau. Bẫy cần nhớ: vé phải thuộc ghế nằm **đúng phòng** của suất chiếu.

</details>

### 10.3. Khó: Moi yêu cầu

Khách nói: "Anh cần phần mềm quản lý **gara sửa xe**. Khách mang xe tới, thợ sửa, thay đồ, tính tiền. Đơn giản lắm." Viết mười câu hỏi bạn sẽ hỏi trước khi vẽ.

<details>
<summary><b>Lời giải</b></summary>

1. Một khách có nhiều xe không? Một xe đổi chủ thì sao?
2. Một lần mang xe tới có thể sửa nhiều việc không?
3. Một việc có thể có mấy thợ cùng làm? Có tính công theo từng thợ không?
4. Có báo giá trước không? Báo giá khác tiền thật thì giữ cả hai không?
5. Phụ tùng lấy từ kho của gara hay khách mang tới?
6. Giá phụ tùng thay đổi thì đơn cũ tính sao?
7. Có bảo hành không? Quay lại bảo hành thì nối với lần sửa nào?
8. Khách trả nhiều lần, hoặc nợ, được không?
9. Khách bỏ ngang, không sửa nữa thì ghi thế nào?
10. Cuối tháng anh cần xem báo cáo gì?

Câu 10 nên hỏi **sớm**: báo cáo cho biết dữ liệu nào không được phép thiếu.

</details>

---

## 11. Câu hỏi ôn tập

### Thực thể

<details>
<summary><b>Câu 1:</b> Thực thể là gì?</summary>

Một loại đối tượng cần lưu, có nhiều cái và phân biệt được với nhau.

</details>

<details>
<summary><b>Câu 2:</b> Làm sao tìm thực thể trong một đoạn mô tả?</summary>

Gạch chân danh từ, rồi hỏi: có nhiều cái không, cần phân biệt không, có thông tin riêng không.

</details>

<details>
<summary><b>Câu 3:</b> Khi nào một danh từ chỉ là thuộc tính?</summary>

Khi nó chỉ là một giá trị, không có thông tin riêng nào khác.

</details>

<details>
<summary><b>Câu 4:</b> "Trung tâm Sao Mai" có phải là thực thể không?</summary>

Không, nếu chỉ có một. Có nhiều chi nhánh thì mới cần.

</details>

<details>
<summary><b>Câu 5:</b> Khóa học và lớp khác nhau thế nào?</summary>

Khóa học là loại, lớp là một lần mở cụ thể có lịch và giáo viên.

</details>

<details>
<summary><b>Câu 6:</b> Thuộc tính tính ra được có nên lưu không?</summary>

Thường không. Lưu ngày sinh thay vì tuổi.

</details>

<details>
<summary><b>Câu 7:</b> Thuộc tính nhiều giá trị nên xử lý thế nào?</summary>

Thường tách thành thực thể riêng.

</details>

### Quan hệ

<details>
<summary><b>Câu 8:</b> Hai câu hỏi để xác định loại quan hệ?</summary>

Một A có mấy B, và một B có mấy A.

</details>

<details>
<summary><b>Câu 9:</b> Loại quan hệ nào gặp nhiều nhất?</summary>

Một nhiều.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao phải nghi ngờ quan hệ một một?</summary>

Có thể gộp chung vào một thực thể, hoặc theo thời gian thì thành một nhiều.

</details>

<details>
<summary><b>Câu 11:</b> Điểm thi thuộc về học viên hay lớp?</summary>

Thuộc về việc học viên đó học lớp đó, tức là đăng ký.

</details>

<details>
<summary><b>Câu 12:</b> N:N có thông tin riêng thì làm gì?</summary>

Biến quan hệ thành một thực thể ở giữa.

</details>

<details>
<summary><b>Câu 13:</b> "Ít nhất mấy" ảnh hưởng gì tới bảng sau này?</summary>

Quyết định khóa ngoại có được `NULL` hay không.

</details>

<details>
<summary><b>Câu 14:</b> Nhân viên có quản lý cũng là nhân viên thì vẽ thế nào?</summary>

Một thực thể có quan hệ nối vòng về chính nó.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao không tách quan hệ ba bên thành ba quan hệ hai bên?</summary>

Mất thông tin: biết từng cặp không suy ra được bộ ba.

</details>

<details>
<summary><b>Câu 16:</b> Thực thể yếu là gì?</summary>

Thực thể không có nghĩa nếu thiếu thực thể chủ, như dòng chi tiết của đơn hàng.

</details>

### Hỏi khách

<details>
<summary><b>Câu 17:</b> Vì sao phải hỏi "có bao giờ hai không"?</summary>

Khách chỉ kể trường hợp bình thường. Một ngoại lệ có thể đổi cả loại quan hệ.

</details>

<details>
<summary><b>Câu 18:</b> Hỏi về thời gian để làm gì?</summary>

Biết có cần giữ giá cũ, người cũ, trạng thái cũ hay không.

</details>

<details>
<summary><b>Câu 19:</b> Câu hỏi nào nên hỏi sớm?</summary>

Cần báo cáo gì, vì nó cho biết dữ liệu nào không được thiếu.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao nên ghi lại câu trả lời của khách?</summary>

Để sau này giải thích được vì sao thiết kế như vậy.

</details>

### Vẽ

<details>
<summary><b>Câu 21:</b> Ký hiệu <code>o{</code> ở một đầu đường nối đọc là gì?</summary>

Không hoặc nhiều.

</details>

<details>
<summary><b>Câu 22:</b> Ký hiệu <code>||</code> đọc là gì?</summary>

Đúng một.

</details>

<details>
<summary><b>Câu 23:</b> Ký hiệu cạnh thực thể nào thì nói về số lượng của ai?</summary>

Của chính thực thể đó.

</details>

<details>
<summary><b>Câu 24:</b> Ba tầng của mô hình dữ liệu là gì?</summary>

Khái niệm, logic, vật lý.

</details>

<details>
<summary><b>Câu 25:</b> Nên cho khách xem tầng nào?</summary>

Tầng khái niệm, và đọc thành lời.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao nên để sơ đồ trong Git cùng code?</summary>

Để nó được cập nhật và xem lại cùng với thay đổi của code.

</details>

### Kiểm tra

<details>
<summary><b>Câu 27:</b> Ba cách kiểm tra bản vẽ?</summary>

Cho dữ liệu thật đi qua, dò từng màn hình, đọc to hai chiều cho khách nghe.

</details>

<details>
<summary><b>Câu 28:</b> "Lớp đổi giáo viên giữa khóa" lộ ra điều gì?</summary>

Để `teacher_id` trong lớp thì mất dấu người dạy trước.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao không tạo thực thể theo từng màn hình?</summary>

Cùng một thứ sẽ bị lưu ở nhiều nơi và lệch nhau.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao sửa trên giấy rẻ hơn sửa trong database?</summary>

Giấy chưa có dữ liệu, chưa có code nào phụ thuộc vào nó.

</details>

---

| [« SQL, bài 16: MySQL và PostgreSQL](../sql/16-mysql-and-postgresql.md) | [Về đầu trang](#bài-1-từ-lời-kể-của-khách-tới-bản-vẽ-entity-relationship-model) | [Bài 2: Từ bản vẽ thành bảng »](./02-relational-mapping.md) |
| :--- | :---: | ---: |
