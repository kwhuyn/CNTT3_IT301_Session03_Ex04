# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

| Tầng | balance | Gọi tiếp | Giá trị trả về |
|---|---|---|---|
| 1 | 1.000.000 | months_to_goal(1.800.000, ...) | (dừng do lỗi ở tầng 4) |
| 2 | 1.800.000 | months_to_goal(2.600.000, ...) | (dừng do lỗi ở tầng 4) |
| 3 | 2.600.000 | months_to_goal(3.400.000, ...) | (dừng do lỗi ở tầng 4) |
| 4 | 3.400.000 | months_to_goal(4.200.000, ...) | Nhận none, tính none + 1 -> lỗi TypeError |
| 5 | 4.200.000 | months_to_goal(5.000.000, ...) | Nhận 0, tính 0 + 1 nhưng quên return -> trả về none |
| 6 | 5.000.000 | (dừng ) | 0 |

Tầng trả về None và lý do: Tầng 5 (balance = 4.200.000) trả về None vì dòng months_to_goal(balance + monthly, goal, monthly) + 1 thiếu từ khóa return; trong Python, hàm kết thúc mà không có return sẽ mặc định trả về None.
Vì sao lỗi là TypeError: Khi tầng 5 trả None về cho tầng 4, tầng 4 thực hiện phép tính None + 1. Python không hỗ trợ phép cộng giữa kiểu NoneType và int nên báo TypeError: unsupported operand type(s) for +: NoneType and 'int'.

## 2. Điều kiện balance == goal và cơ sở đúng

Với balance = 0, goal = 1.000.000, monthly = 300.000, giá trị balance qua các tháng là: 0 -> 300.000 -> 600.000 -> 900.000 -> 1.200.000 -> 1.500.000 -> ...
Điều kiện balance == goal luon sai vì số dư nhảy vượt qua 1.000.000. Hàm gọi đệ quy vô hạn cho đến khi tràn ngăn xếp và báo RecursionError.
Cách sửa cơ sở: Đổi if balance == goal: thành if balance >= goal: để dừng ngay khi số dư đã bằng hoặc vượt mục tiêu.

## 3. Góp 0đ: kiểm tra cần thêm

Với mức góp monthly = 0 (hoặc số âm) khi balance < goal, mỗi lần gọi tiếp balance + monthly không tăng lên nên hông tiến về cơ sở, gây lặp vô hạn và báo RecursionError.
Kiểm tra cần thêm: Thêm if monthly <= 0: return None và đặt ngay sau điều kiện cơ sở if balance >= goal: return 0 (trước khi bước vào đệ quy/vòng lặp). Đặt sau balance >= goal để đảm bảo nếu số dư đã đủ mục tiêu sẵn thì vẫn trả về 0 tháng.

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError

Mục tiêu 100.000.000đ, bắt đầu từ 0đ, góp 50.000đ/tháng cần 2.000 tháng, tương ứng 2.001 tầng đệ quy (tầng 1 là 0đ đến tầng 2.001 là 100.000.000đ).
Vì sao vẫn RecursionError :Giới hạn độ sâu ngăn xếp (call stack) mặc định của Python là khoảng 1.000 tầng (sys.getrecursionlimit()). 2.001 tầng vượt quá giới hạn này nên vẫn ném ra RecursionError.

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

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