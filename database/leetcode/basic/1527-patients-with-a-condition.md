# 1527. Patients With a Condition

> **Mức độ:** Easy · **Kiến thức:** `LIKE`, `%`, `OR` · [Đề gốc trên LeetCode](https://leetcode.com/problems/patients-with-a-condition/)

## Đề bài

Bảng `Patients` lưu bệnh nhân của một bệnh viện:

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `patient_id` | `INT` | Mã bệnh nhân, khóa chính |
| `patient_name` | `VARCHAR` | Tên bệnh nhân |
| `conditions` | `VARCHAR` | Các mã bệnh. Có nhiều mã thì cách nhau bằng dấu cách, không có bệnh thì để trống |

Mã của bệnh tiểu đường loại 1 luôn **bắt đầu bằng** `DIAB1`, ví dụ `DIAB100`.

**Yêu cầu:** tìm mã, tên và các mã bệnh của những bệnh nhân mắc tiểu đường loại 1. Thứ tự kết quả tùy ý.

**Ví dụ:**

Bảng `Patients`:

| patient_id | patient_name | conditions |
| ---: | :--- | :--- |
| 1 | An | YFEV COUGH |
| 2 | Bình |  |
| 3 | Chi | DIAB100 MYOP |
| 4 | Dũng | ACNE DIAB100 |
| 5 | Em | DIAB201 |
| 6 | Giang | SADIAB100 |

Kết quả cần in ra:

| patient_id | patient_name | conditions |
| ---: | :--- | :--- |
| 3 | Chi | DIAB100 MYOP |
| 4 | Dũng | ACNE DIAB100 |

## Đáp án

```sql
SELECT patient_id, patient_name, conditions
FROM Patients
WHERE conditions LIKE 'DIAB1%'
   OR conditions LIKE '% DIAB1%';
```

## Giải thích

Trong `LIKE`, dấu `%` nghĩa là "bất kỳ chuỗi nào, kể cả chuỗi rỗng". Mã `DIAB1...` có thể đứng ở hai vị trí, nên cần hai mẫu:

1. `'DIAB1%'`: mã đứng **ngay đầu chuỗi**, như `DIAB100 MYOP`.
2. `'% DIAB1%'`: mã đứng **sau một dấu cách**, như `ACNE DIAB100`. Dấu cách trước chữ `DIAB1` bảo đảm đây là chỗ bắt đầu của một mã mới.

Áp vào ví dụ:

| Bệnh nhân | `conditions` | Kết luận |
| :--- | :--- | :--- |
| An | `YFEV COUGH` | Loại, không có `DIAB1` |
| Bình | (trống) | Loại |
| Chi | `DIAB100 MYOP` | **Lấy**, khớp mẫu 1 |
| Dũng | `ACNE DIAB100` | **Lấy**, khớp mẫu 2 |
| Em | `DIAB201` | Loại, là `DIAB2` chứ không phải `DIAB1` |
| Giang | `SADIAB100` | Loại, `DIAB1` nằm giữa một mã khác |

**Lỗi hay gặp:**

- Gộp thành `'%DIAB1%'` cho gọn: Giang bị lấy nhầm.
- Chỉ viết `'DIAB1%'`: bỏ sót Dũng.
- Quên dấu cách trong `'% DIAB1%'`: mẫu này trở thành `'%DIAB1%'` và lại lấy nhầm Giang.
