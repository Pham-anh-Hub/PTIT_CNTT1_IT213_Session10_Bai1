# Bài tập 1

## Bảng so sánh

| Tiêu chí         | A: PostgreSQL | B: PostgreSQL + ClickHouse | C: External PostgreSQL   |
| ---------------- | ------------- | -------------------------- | ------------------------ |
| Bảo mật          | Khá           | Tốt                        | **Rất tốt**              |
| CPU/RAM          | **Thấp**      | Cao                        | Trung bình               |
| Chi phí          | **Thấp**      | Cao                        | Trung bình/Cao           |
| Triển khai       | **Dễ**        | Khó                        | Trung bình               |
| Backup/Recovery  | Trung bình    | Khó                        | **Tốt nhất**             |
| Khả năng mở rộng | Thấp          | **Cao**                    | Cao                      |
| Phù hợp          | Development   | Production lớn             | **Production RikkeiPay** |

## Lựa chọn

**Chọn C – External PostgreSQL.**

Lý do:

* RikkeiPay xử lý **dữ liệu tài chính**, nên bảo mật và an toàn dữ liệu là ưu tiên cao nhất.
* Database độc lập với Docker → giảm rủi ro mất dữ liệu khi container/server gặp sự cố.
* Có thể dùng AWS RDS/Managed PostgreSQL để có **backup, snapshot và recovery** tốt.
* Dễ mở rộng và giảm thời gian downtime.

## Phương án bị loại

* **A:** Nhẹ và dễ nhưng **không phù hợp production lớn**, khả năng mở rộng và analytics hạn chế.
* **B:** Hiệu năng analytics tốt nhưng **tốn RAM/CPU, chi phí cao và backup phức tạp**.

**Kết luận:**

> **A → Development | B → Analytics lớn | C → RikkeiPay Production (tối ưu nhất).**
