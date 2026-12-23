# 1527. Patients With a Condition

[Xem đề gốc trên LeetCode](https://leetcode.com/problems/patients-with-a-condition/)

## Đề bài

Bảng `Patients`:

| Cột | Ý nghĩa |
| :--- | :--- |
| `patient_id` | Mã bệnh nhân, khóa chính |
| `patient_name` | Tên bệnh nhân |
| `conditions` | Các mã bệnh, cách nhau bằng dấu cách, ví dụ `ACNE DIAB100` |

Mã bệnh tiểu đường loại 1 luôn bắt đầu bằng `DIAB1`. Tìm mã, tên và các mã bệnh của những bệnh nhân mắc bệnh này.

## Đáp án

```sql
SELECT patient_id, patient_name, conditions
FROM Patients
WHERE conditions LIKE 'DIAB1%'
   OR conditions LIKE '% DIAB1%';
```

## Giải thích

- `'DIAB1%'`: mã đứng ngay đầu chuỗi, ví dụ `DIAB100 MYOP`.
- `'% DIAB1%'`: mã đứng sau một dấu cách, ví dụ `ACNE DIAB100`.
- Không gộp thành `'%DIAB1%'`, vì sẽ nhận nhầm mã khác có chứa chữ này ở giữa, ví dụ `SADIAB100`.
