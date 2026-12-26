# 3451. Find Invalid IP Addresses

> **Mức độ:** Hard · **Kiến thức:** `REGEXP`, `NOT`, `GROUP BY` · **Ôn lại:** [LIKE](../../sql/02-data-manipulation.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-invalid-ip-addresses/)

## 1. Đề bài

### Bối cảnh

Máy chủ web ghi nhật ký mỗi lần có người truy cập, kèm địa chỉ IP. Một số dòng có IP sai định dạng, cần tìm ra để kiểm tra.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `log_id` | `INT` | Mã dòng nhật ký, không trùng nhau |
| `ip` | `VARCHAR` | Địa chỉ IP |
| `status_code` | `INT` | Mã trạng thái HTTP |

### Yêu cầu

Tìm các IP **không hợp lệ** và số lần mỗi IP đó xuất hiện (`invalid_count`). Một IP không hợp lệ khi có **ít nhất một** trong ba lỗi:

- Có số **lớn hơn 255**.
- Có số 0 **đứng đầu** một số, như `01`.
- Không có đúng **4 số**.

Xếp theo `invalid_count` giảm dần, rồi `ip` giảm dần.

### Ví dụ

**Bảng `logs`:**

| log_id | ip | status_code |
| ---: | :--- | ---: |
| 1 | 192.168.1.1 | 200 |
| 2 | 256.1.2.3 | 404 |
| 3 | 192.168.001.1 | 200 |
| 4 | 10.0.0.255 | 200 |
| 5 | 192.168.1 | 500 |
| 6 | 256.1.2.3 | 404 |
| 7 | 192.168.001.1 | 200 |

**Kết quả cần in ra:**

| ip | invalid_count |
| :--- | ---: |
| 256.1.2.3 | 2 |
| 192.168.001.1 | 2 |
| 192.168.1 | 1 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS logs;
CREATE TABLE logs (log_id INT PRIMARY KEY, ip VARCHAR(30), status_code INT);

INSERT INTO logs VALUES (1, '192.168.1.1', 200), (2, '256.1.2.3', 404), (3, '192.168.001.1', 200), (4, '10.0.0.255', 200), (5, '192.168.1', 500), (6, '256.1.2.3', 404), (7, '192.168.001.1', 200);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, 192.168.001.1, 200` nghĩa là "lần truy cập số 3 đến từ địa chỉ 192.168.001.1, máy chủ trả về mã 200". Số thứ ba viết là `001`, có số 0 đứng đầu nên không hợp lệ.

Liệt kê mọi kiểu **sai** rất mệt, và dễ sót. Làm ngược lại: mô tả đúng một kiểu **đúng**, rồi lấy những gì **không** khớp.

Một IP đúng gồm 4 số nối bằng dấu chấm. Mỗi số từ 0 tới 255, không có số 0 đứng đầu. Chia khoảng 0 tới 255 theo số chữ số:

| Khoảng | Viết bằng regex |
| :--- | :--- |
| 0 tới 9, và 10 tới 99 | `[1-9]?[0-9]` |
| 100 tới 199 | `1[0-9][0-9]` |
| 200 tới 249 | `2[0-4][0-9]` |
| 250 tới 255 | `25[0-5]` |

Ở dòng đầu, `[1-9]?` nghĩa là "có thể có một chữ số từ 1 tới 9". Nhờ vậy `7` và `42` hợp lệ, còn `07` thì không.

## 3. Đáp án

```sql
SELECT ip, COUNT(*) AS invalid_count
FROM logs
WHERE ip NOT REGEXP '^((25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])[.]){3}(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])$'
GROUP BY ip
ORDER BY invalid_count DESC, ip DESC;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `(25[0-5]\|2[0-4][0-9]\|...)` | Một số từ 0 tới 255, không có số 0 đứng đầu. Dấu gạch đứng nghĩa là "hoặc" |
| `(số[.]){3}` | Ba lần "một số rồi dấu chấm" |
| số cuối cùng, rồi `$` | Số thứ tư, và hết chuỗi. Không được có gì thêm |
| `NOT REGEXP` | Lấy những IP **không** khớp mẫu đúng |
| `COUNT(*)` | Đếm mỗi IP sai xuất hiện mấy lần |
| `ORDER BY invalid_count DESC, ip DESC` | Cả hai cột đều giảm dần, phải ghi `DESC` hai lần |

Đọc thành lời: "Lấy những IP không đúng dạng bốn số từ 0 tới 255, đếm số lần xuất hiện, xếp từ nhiều xuống ít."

### Câu lệnh chạy từng bước

**Bước 1. `FROM logs`:** 7 dòng nhật ký.

**Bước 2. `WHERE ip NOT REGEXP ...`:** bỏ các IP đúng, còn 5 dòng.

**Bước 3. `GROUP BY ip`:** 3 nhóm.

**Bước 4. `COUNT(*)` và `ORDER BY`:** đếm rồi xếp.

| ip | nhận xét | số lần |
| :--- | :--- | ---: |
| 192.168.1.1 | Hợp lệ | 1 |
| 256.1.2.3 | 256 lớn hơn 255 | 2 |
| 192.168.001.1 | Số 0 đứng đầu: 001 | 2 |
| 10.0.0.255 | Hợp lệ | 1 |
| 192.168.1 | Chỉ có 3 số | 1 |

**Cách không dùng regex dài**, kiểm tra từng lỗi một. Dễ đọc hơn khi mới học:

```sql
SELECT ip, COUNT(*) AS invalid_count
FROM logs
WHERE CHAR_LENGTH(ip) - CHAR_LENGTH(REPLACE(ip, '.', '')) <> 3
   OR ip REGEXP '(^|[.])0[0-9]'
   OR SUBSTRING_INDEX(ip, '.', 1) > 255
   OR SUBSTRING_INDEX(SUBSTRING_INDEX(ip, '.', 2), '.', -1) > 255
   OR SUBSTRING_INDEX(SUBSTRING_INDEX(ip, '.', 3), '.', -1) > 255
   OR SUBSTRING_INDEX(ip, '.', -1) > 255
GROUP BY ip
ORDER BY invalid_count DESC, ip DESC;
```

Dòng đầu tiên đếm dấu chấm bằng mẹo: độ dài trước trừ độ dài sau khi xóa hết dấu chấm. Bốn số thì có đúng ba dấu chấm.

### Lỗi hay gặp

**1. Dùng `[0-9]{1,3}` cho mỗi số.** `256` và `001` đều khớp, nên bị coi là đúng.

**2. Quên `^` hoặc `$`.** IP có năm số `1.2.3.4.5` chứa đoạn `1.2.3.4` đúng mẫu, nên lọt qua.

**3. Viết `ORDER BY invalid_count, ip DESC`.** `DESC` chỉ áp dụng cho cột ngay trước nó, `invalid_count` thành tăng dần.
