# 550. Game Play Analysis IV

> **Mức độ:** Medium · **Kiến thức:** Truy vấn con, `DATE_ADD`, tỷ lệ · **Ôn lại:** [truy vấn con](../../sql/06-subqueries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/game-play-analysis-iv/)

## 1. Đề bài

### Bối cảnh

Vẫn là bảng `Activity` của [bài 511](../group-by/0511-game-play-analysis-i.md). Nhà phát triển muốn biết trò chơi có đủ hấp dẫn để người ta **quay lại ngay hôm sau** không.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `player_id` | `INT` | Mã người chơi |
| `device_id` | `INT` | Mã thiết bị |
| `event_date` | `DATE` | Ngày chơi. Cùng với `player_id` là **khóa chính** |
| `games_played` | `INT` | Số ván |

### Yêu cầu

Tính **tỷ lệ** người chơi đăng nhập lại vào đúng ngày **ngay sau ngày đầu tiên** của họ, trên tổng số người chơi. Làm tròn 2 chữ số, cột tên `fraction`.

### Ví dụ

**Bảng `Activity`:**

| player_id | device_id | event_date | games_played |
| ---: | ---: | :--- | ---: |
| 1 | 2 | 2026-03-01 | 5 |
| 1 | 2 | 2026-03-02 | 6 |
| 2 | 3 | 2026-06-25 | 1 |
| 3 | 1 | 2026-03-02 | 0 |
| 3 | 4 | 2026-03-05 | 5 |
| 3 | 4 | 2026-03-06 | 2 |

**Kết quả cần in ra:**

| fraction |
| ---: |
| 0.33 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Activity;
CREATE TABLE Activity (player_id INT, device_id INT, event_date DATE, games_played INT, PRIMARY KEY (player_id, event_date));

INSERT INTO Activity VALUES (1, 2, '2026-03-01', 5), (1, 2, '2026-03-02', 6), (2, 3, '2026-06-25', 1), (3, 1, '2026-03-02', 0), (3, 4, '2026-03-05', 5), (3, 4, '2026-03-06', 2);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 2, 2026-03-02, 6` nghĩa là "ngày 2/3, người chơi 1 dùng thiết bị 2, chơi 6 ván". Ngày đầu tiên của họ là 1/3, nên đây đúng là ngày ngay sau.

Chia thành ba câu hỏi nhỏ:

1. Ngày đầu tiên của mỗi người? (bài 511)
2. Ai có dòng nào đúng bằng **ngày đầu + 1**?
3. Số người đó chia cho tổng số người.

Người 3 chơi hai ngày liền nhau (5/3 và 6/3), nhưng ngày **đầu tiên** của họ là 2/3. Hôm sau (3/3) không chơi, nên **không tính**.

## 3. Đáp án

```sql
SELECT ROUND(COUNT(a.player_id) / COUNT(f.player_id), 2) AS fraction
FROM (
    SELECT player_id, MIN(event_date) AS first_day
    FROM Activity
    GROUP BY player_id
) AS f
LEFT JOIN Activity AS a
       ON a.player_id = f.player_id
      AND a.event_date = DATE_ADD(f.first_day, INTERVAL 1 DAY);
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| Bảng con `f` | Ngày đầu tiên của mỗi người, mỗi người một dòng |
| `DATE_ADD(f.first_day, INTERVAL 1 DAY)` | Ngày đầu tiên cộng thêm một ngày |
| `LEFT JOIN Activity AS a ON ...` | Tìm xem hôm đó họ có chơi không, không có thì `NULL` |
| `COUNT(a.player_id)` | Số người có chơi hôm sau |
| `COUNT(f.player_id)` | Tổng số người |

Đọc thành lời: "Tìm ngày đầu tiên của từng người, xem hôm sau họ có quay lại không, rồi chia số người quay lại cho tổng số người."

### Câu lệnh chạy từng bước

**Bước 1. Bảng con `f`:** 6 dòng gom thành 3 người, mỗi người một ngày đầu tiên.

**Bước 2. `LEFT JOIN`:** người 1 tìm thấy ngày hôm sau, người 2 và 3 thì không.

**Bước 3. Hai `COUNT`:** đếm số người quay lại và tổng số người.

**Bước 4. `ROUND(..., 2)`:** chia rồi làm tròn.

Bảng con `f` mỗi người một dòng. `LEFT JOIN` tìm dòng của ngày hôm sau, không có thì `NULL`:

| người | ngày đầu | hôm sau | tìm thấy |
| ---: | :--- | :--- | :--- |
| 1 | 2026-03-01 | 2026-03-02 | 2026-03-02 |
| 2 | 2026-06-25 | 2026-06-26 | `NULL` |
| 3 | 2026-03-02 | 2026-03-03 | `NULL` |

- `COUNT(a.player_id)` bỏ qua `NULL`: 1.
- `COUNT(f.player_id)` đếm mọi người: 3.
- 1 / 3 = 0,33.

### Lỗi hay gặp

**1. Đếm "có hai ngày liền nhau bất kỳ".** Người 3 bị tính nhầm. Phải so với ngày **đầu tiên**.

**2. Mẫu số đếm số dòng của `Activity`.** Ra 1 / 6. Đề hỏi trên tổng số **người**.

**3. Viết `f.first_day + 1`.** MySQL đổi ngày thành số: ngày 31/3 cộng 1 thành `20260332`, không phải là ngày nào cả. Luôn dùng `INTERVAL 1 DAY`.
