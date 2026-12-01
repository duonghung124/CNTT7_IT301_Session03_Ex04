# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

| Tầng | balance | Gọi tiếp | Giá trị trả về trong code cũ |
|---|---|---|---|
| 1 | 1.000.000 | 1.800.000 | Không trả về do lỗi lan truyền |
| 2 | 1.800.000 | 2.600.000 | Không trả về do lỗi lan truyền |
| 3 | 2.600.000 | 3.400.000 | Không trả về do lỗi lan truyền |
| 4 | 3.400.000 | 4.200.000 | TypeError |
| 5 | 4.200.000 | 5.000.000 | None |
| 6 | 5.000.000 | Không gọi tiếp | 0 |

Tầng 6 gặp điều kiện cơ sở nên trả về 0. Tầng 5 tính được 0 + 1 = 1 nhưng không có lệnh return nên Python tự trả về None. Tầng 4 nhận None và cố tính None + 1. Hai kiểu dữ liệu này không cộng được với nhau nên xảy ra TypeError. Lỗi lan lên các tầng còn lại.

Nếu thêm return vào bước đệ quy, giá trị trả về từ tầng 6 đến tầng 1 lần lượt là 0, 1, 2, 3, 4, 5.

## 2. Điều kiện balance == goal và cơ sở đúng

Với balance = 0, goal = 1.000.000, monthly = 300.000, số dư lần lượt là 0, 300.000, 600.000, 900.000, 1.200.000, ...

Số dư không bao giờ bằng đúng 1.000.000. Sau tháng thứ tư, số dư đã vượt mục tiêu nhưng hàm cũ vẫn gọi tiếp, cuối cùng gây RecursionError.

Cần sửa điều kiện cơ sở thành:

```python
if balance >= goal:
    return 0
```

Khi đó hàm dừng ngay khi đủ hoặc vượt mục tiêu.

## 3. Góp 0đ: kiểm tra cần thêm

Nếu monthly = 0, balance + monthly vẫn bằng balance. Lời gọi đệ quy không tiến về điều kiện cơ sở nếu chưa đủ tiền. Nếu monthly âm, số dư còn giảm dần.

Cần kiểm tra monthly <= 0 và trả về None, đặt sau điều kiện balance >= goal và trước bước đệ quy. Như vậy người đã đủ tiền vẫn nhận 0 tháng ngay cả khi không góp thêm.

```python
if monthly <= 0:
    return None
```

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError

Bắt đầu từ 0đ, số tháng cần góp là 100.000.000 / 50.000 = 2.000 tháng.

Cách đệ quy đã sửa cần 2.000 lần gọi tiếp, tức tổng cộng 2.001 khung hàm, tính cả lần gọi ban đầu và tầng cơ sở. Python thường giới hạn độ sâu đệ quy khoảng 1.000 tầng (có thể xem bằng sys.getrecursionlimit()). Vì vậy chương trình vẫn có thể báo RecursionError trước khi đạt mục tiêu.

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

```python
def months_to_goal(balance, goal, monthly):
    if balance >= goal:
        return 0
    if monthly <= 0:
        return None

    months = 0
    while balance < goal:
        balance += monthly
        months += 1

    return months
```

Mỗi vòng lặp tương ứng một tháng. Số dư tăng thêm monthly và biến months tăng 1. Khi số dư bằng hoặc vượt mục tiêu, vòng lặp dừng và trả về số tháng.

| Cách | Thời gian với n tháng | Bộ nhớ phụ |
|---|---|---|
| Đệ quy | O(n) | O(n) |
| Vòng lặp | O(n) | O(1) |

Đệ quy giữ các khung hàm chưa hoàn thành trên call stack. Vòng lặp chỉ cập nhật các biến hiện có, không tạo thêm khung gọi hàm theo số tháng.

## 6. Vì sao không dùng sys.setrecursionlimit(100000)

Việc tăng giới hạn đệ quy chỉ trì hoãn lỗi, không khắc phục bộ nhớ O(n) và không xử lý các lỗi logic. Nếu số tầng quá lớn, chương trình có thể tiêu tốn nhiều bộ nhớ hoặc làm trình thông dịch bị sập. Vòng lặp phù hợp hơn vì bộ nhớ phụ O(1), không phụ thuộc vào giới hạn đệ quy.

## 7. Bốn bộ dữ liệu thử

| Trường hợp | balance | goal | monthly | Kết quả mong đợi |
|---|---:|---:|---:|---|
| Số dư vượt mục tiêu | 6.000.000 | 5.000.000 | 800.000 | 0 tháng |
| Góp vượt ở tháng cuối | 0 | 1.000.000 | 300.000 | 4 tháng |
| Góp 0đ | 1.000.000 | 5.000.000 | 0 | None |
| Mục tiêu cần 20.000 tháng | 0 | 20.000.000 | 1.000 | 20.000 tháng |
