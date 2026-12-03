# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng

* Chỉ kiểm tra if len(transactions) == 1: mà không có trường hợp cơ sở cho list rỗng []. Khi gọi largest([]), điều kiện len == 1 sai, hàm tiếp tục gọi largest([][1:]) (vẫn là []) vô hạn lần cho đến khi văng lỗi RecursionError: maximum recursion depth exceeded.
* Cơ sở đúng: Phải thêm if not transactions: return None trước trường hợp len(transactions) == 1 để dừng ngay khi list rỗng và trả về None đúng như mô tả.

## 2. Cây lời gọi


| List      | Số lời gọi (mã cũ) |
| --------- | ----------------------- |
| [1, 2, 3] | 7                       |
| [3, 2, 1] | 3                       |

## 3. Số lời gọi đo được với list tăng dần


| Độ dài | Số lời gọi (mã cũ) |
| --------- | ----------------------- |
| 10        | 1.023                   |
| 15        | 32.767                  |
| 20        | 1.048.575               |

Vì sao list giảm dần nhanh:

* Ở mọi bước, transactions[0] luôn lớn hơn largest(transactions[1:]), nên điều kiện if luôn đúng và hàm trả về transactions[0] ngay, không bao giờ chạy xuống lời gọi largest(transactions[1:]) thứ hai. Tổng số lời gọi chỉ bằng đúng n.

## 4. Phần ghép mới; số lời gọi; Big-O

* Phần ghép mới: Lưu kết quả đệ quy vào biến largest\_rest = largest(transactions[1:]) một lần duy nhất rồi dùng lại cả khi so sánh lẫn khi trả về.
* Số lời gọi: Với list độ dài n >= 1, chỉ gọi đệ quy đúng n lần , không còn bị nhân đôi cây lời gọi.
* Big-O :
  * Số lời gọi hàm giảm từ O(2^n) (trường hợp xấu nhất) xuống O(n).
  * Tuy nhiên, do mỗi lần gọi vẫn cắt lát transactions[1:] tốn O(n), tổng độ phức tạp thời gian của hàm là O(n²) (và không gian bộ nhớ cho các lát cắt là O(n²), độ sâu ngăn xếp là O(n)).

## 5. Chi phí sao chép lát cắt

* Phép transactions[1:] không làm thay đổi list gốc, nhưng mỗi lần cắt sẽ tạo một list mới sao chép toàn bộ phần tử còn lại.
* Tổng số phần tử phải sao chép qua n tầng đệ quy là (n - 1) + (n - 2) + ... + 1 = n(n - 1) / 2 = O(n²).
* Nếu muốn đạt O(n) thời gian thực sự, cần truyền thêm chỉ số bắt đầu index thay vì cắt lát transactions[1:].

## 6. Bộ dữ liệu thử


| Đầu vào                                | Kết quả mong đợi | Kết quả sau khi sửa |
| ----------------------------------------- | -------------------- | ---------------------- |
| [150000, 2500000, 49000, 1000000, 320000] | 2500000              | 2500000                |
| [75000]                                   | 75000                | 75000                  |
| []                                        | None                 | None                   |
| [10000 * k for k in range(1, 31)]         | 300000               | 300000                 |
| [3, 2, 1]                                 | 3                    | 3                      |
| [5, 5, 5]                                 | 5                    | 5                      |
