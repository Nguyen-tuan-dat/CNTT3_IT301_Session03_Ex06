# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. `largest([])` và cơ sở đúng

Mã cũ chỉ có trường hợp cơ sở `len(transactions) == 1`. Khi ta truyền list rỗng, điều kiện này sai nên chương trình chạy xuống `transactions[0]`. List rỗng không có phần tử ở chỉ số `0`, vì vậy Python phát sinh `IndexError`.
Ta cần xử lý list rỗng trước khi truy cập phần tử:

```python
if len(transactions) == 0:
    return None
if len(transactions) == 1:
    return transactions[0]
```

Như vậy thì list rỗng sẽ trả về `None`, còn list một phần tử trả về chính phần tử đó.

## 2. Cây lời gọi

Cây dưới đây tính cả những lời gọi lặp lại do mã cũ gọi `largest()` hai lần
trên cùng phần còn lại.

Với `[1, 2, 3]` (tăng dần):

```text
largest([1, 2, 3])                         # 1
├── largest([2, 3])                        # 2: lần gọi trong phép so sánh
│   ├── largest([3])                       # 3
│   └── largest([3])                       # 4: gọi lại vì 2 không lớn hơn 3
└── largest([2, 3])                        # 5: gọi lại vì 1 không lớn hơn 3
    ├── largest([3])                       # 6
    └── largest([3])                       # 7
```

Tổng cộng **7 lời gọi**.

Với `[3, 2, 1]` (giảm dần):

```text
largest([3, 2, 1])              
└── largest([2, 1])                     
    └── largest([1])                       
```
| List	| Số lời gọi |
|---:|---:|
| [1, 2, 3] | 7 |
| [3, 2, 1] | 3 |	

Tổng cộng **3 lời gọi**. Ở mỗi tầng, phần tử đầu lớn hơn kết quả phần còn lại,
nên hàm trả về ngay và không thực hiện lời gọi đệ quy thứ hai.

## 3. Số lời gọi đo được với list tăng dần

Có thể thêm biến đếm toàn cục để kiểm chứng số lời gọi của mã cũ:

```python
calls = 0
def largest(transactions):
    global calls
    calls += 1
    if len(transactions) == 1:
        return transactions[0]
    if transactions[0] > largest(transactions[1:]):
        return transactions[0]
    return largest(transactions[1:])
```

Với list tăng dần, nhánh `if` luôn sai nên mỗi tầng gọi lại cùng bài toán con
hai lần. Công thức là `T(1) = 1`, `T(n) = 1 + 2*T(n-1)`, suy ra
`T(n) = 2**n - 1`.

| Độ dài | Số lời gọi |
|---:|---:|
| 10 | 1.023 |
| 15 | 32.767 |
| 20 | 1.048.575 |

List giảm dần nhanh hơn vì điều kiện `transactions[0] > largest(...)` đúng
ở mỗi tầng. Kết quả phần còn lại được dùng để so sánh, sau đó hàm trả về luôn;
không phát sinh lời gọi thứ hai. Vì vậy số lời gọi của list giảm dần dài `n`
chỉ là `n`.

## 4. Phần ghép mới; số lời gọi; Big-O

Sau khi sửa, gọi đệ quy đúng một lần và lưu kết quả vào biến:

```python
largest_rest = largest(transactions[1:])
if transactions[0] > largest_rest:
    return transactions[0]
return largest_rest
```

Với list không rỗng dài `n`, hàm có đúng **n lời gọi** (mỗi độ dài từ `n`
giảm dần đến `1` là một lời gọi). Trường hợp list rỗng có một lời gọi và trả
về `None`.

Nếu chỉ đếm số lần gọi và phép so sánh thì là `O(n)`. Tuy nhiên, trong Python,
`transactions[1:]` tạo một list mới và sao chép các phần tử của lát cắt.
Tổng chi phí sao chép là bậc hai, nên **độ phức tạp thời gian thực tế của
phiên bản dùng lát cắt là O(n²)**.

## 5. Chi phí sao chép lát cắt

Với list dài `n`, các lời gọi lần lượt tạo lát cắt có độ dài:

`n-1, n-2, ..., 2, 1, 0`

Lát cắt rỗng không cần tạo thêm ở đây vì độ dài 1 là trường hợp cơ sở. Tổng
số phần tử được sao chép là:

`(n-1) + (n-2) + ... + 1 = n(n-1)/2`

Do đó chi phí sao chép là `O(n²)`. Với yêu cầu nghiệp vụ chỉ vài trăm giao dịch thì
mỗi tháng, lượng sao chép này thường vẫn nhỏ và phiên bản đã sửa tránh được
hiện tượng số lời gọi tăng theo cấp số nhân. Nếu dữ liệu lớn hơn nhiều, có thể
thiết kế đệ quy dùng chỉ số để tránh tạo lát cắt, nhưng bài này yêu cầu giữ
cách đệ quy trên danh sách.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---:|---:|
| `[]` | `None` | `None` |
| `[75000]` | `75000` | `75000` |
| `[10000, 20000, 30000]` | `30000` | `30000` |
| `[50000, 90000, 90000, 20000]` | `90000` | `90000` |