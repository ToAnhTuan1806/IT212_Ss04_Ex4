# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

## Đáp án lựa chọn: Phương án B

---

# Phân tích lý do lựa chọn

Phương án B là phương án tối ưu nhất vì thể hiện đúng kỹ thuật **Iterative Prompting (Prompt lặp tối ưu hóa)**.

Iterative Prompting là quá trình làm việc nhiều vòng với AI:

1. Đánh giá kết quả AI tạo ra.
2. Xác định điểm chưa phù hợp.
3. Cung cấp phản hồi cụ thể.
4. Yêu cầu AI cải thiện dựa trên tiêu chí kỹ thuật.

Trong trường hợp này, AI đã tạo ra thuật toán Fibonacci bằng đệ quy đơn giản nhưng không tối ưu.

Code ban đầu:

```java
public static long fib(int n) {

    if (n <= 1) return n;

    return fib(n - 1) + fib(n - 2);

}
```

---

# Phân tích vấn đề của thuật toán ban đầu

Thuật toán đệ quy trên có cách hoạt động:

Ví dụ:

```text
fib(5)

= fib(4) + fib(3)

= (fib(3)+fib(2)) + (fib(2)+fib(1))
```

Các giá trị Fibonacci nhỏ bị tính lại nhiều lần.

Điều này gây:

- Lãng phí tài nguyên.
- Thời gian chạy tăng rất nhanh.
- Ứng dụng có thể bị treo khi n lớn.

Độ phức tạp thời gian:

```text
O(2^N)
```

Khi tính:

```text
fib(50)
```

số lượng phép tính tăng rất lớn.

---

# Phân tích phương án B

Nội dung:

```text
Hàm fib đệ quy trên có độ phức tạp O(2N), gây treo hệ thống khi n = 50.
Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động
(Dynamic Programming - Tabulation hoặc Memoization)
để đưa độ phức tạp thời gian về O(N)
và độ phức tạp không gian O(1) hoặc O(N).
Giữ nguyên kiểu trả về long.
```

---

## 1. Cụ thể về vấn đề thuật toán

Prompt chỉ rõ:

- Thuật toán hiện tại là đệ quy.
- Độ phức tạp lớn.
- Không phù hợp với dữ liệu lớn.

AI hiểu chính xác nguyên nhân cần tối ưu.

---

## 2. Đưa ra hướng giải quyết

Prompt yêu cầu:

```text
Dynamic Programming
```

Đây là hướng tối ưu phù hợp.

Có hai cách:

### Tabulation

Tính từ nhỏ đến lớn:

```text
fib(0)
fib(1)
fib(2)
...
fib(n)
```

Không tính lại giá trị cũ.

---

### Memoization

Lưu kết quả những lần tính trước.

Nếu cần lại sẽ lấy ra thay vì tính lại.

---

## 3. Có ràng buộc kỹ thuật rõ ràng

Prompt yêu cầu:

```text
Độ phức tạp O(N)
```

và:

```text
Giữ nguyên kiểu trả về long
```

Điều này giúp AI không tạo ra giải pháp khác làm thay đổi chương trình.

---

# Kết quả sau khi tối ưu

Ví dụ thuật toán Tabulation:

```java
public class Fibonacci {


    public static long fib(int n) {


        if (n <= 1) {
            return n;
        }


        long a = 0;
        long b = 1;


        for (int i = 2; i <= n; i++) {

            long temp = a + b;

            a = b;
            b = temp;

        }


        return b;
    }

}
```

---

Độ phức tạp:

Thời gian:

```text
O(N)
```

Bộ nhớ:

```text
O(1)
```

Tốt hơn rất nhiều so với đệ quy ban đầu.

---

# Vì sao phương án B thể hiện đúng Iterative Prompting?

Phương án B thực hiện đúng quy trình:

| Giai đoạn | Thực hiện |
|---|---|
| Đánh giá | Nhận ra code Fibonacci chạy chậm |
| Nhận diện lỗi | Phát hiện độ phức tạp O(2^N) |
| Tinh chỉnh | Yêu cầu Dynamic Programming O(N) |

Người dùng không bỏ qua kết quả AI mà phản hồi cụ thể để AI cải thiện.

---

# Phân tích phương án A

Nội dung:

```text
Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi.
```

Phương án A chưa đạt yêu cầu.

Lý do:

- Không chỉ rõ nguyên nhân gây chậm.
- Không cung cấp độ phức tạp hiện tại.
- Không yêu cầu thuật toán cụ thể.

AI có thể chọn một phương pháp bất kỳ, không đảm bảo:

- O(N).
- Dynamic Programming.
- Giữ nguyên kiểu dữ liệu.

Kết quả có thể vẫn chưa tối ưu.

---

# Phân tích phương án C

Nội dung:

```text
Hãy viết lại code tính Fibonacci bằng Java Stream API
để code chạy song song cho nhanh hơn.
```

Phương án C không phù hợp.

## Vấn đề 1: Sai hướng tối ưu

Fibonacci không phải bài toán phù hợp để dùng Stream API.

Stream chủ yếu dùng cho:

- Xử lý tập dữ liệu.
- Biến đổi collection.
- Lọc dữ liệu.

Không giải quyết vấn đề tính toán lặp.

---

## Vấn đề 2: Parallel không đảm bảo nhanh hơn

Chạy song song có thể gây:

- Chi phí tạo thread.
- Quản lý tài nguyên.
- Phức tạp hơn.

Với Fibonacci đệ quy, việc song song hóa còn có thể làm tăng overhead.

---

## Vấn đề 3: Không có ràng buộc độ phức tạp

Prompt không yêu cầu:

- O(N).
- Dynamic Programming.
- Giữ nguyên kiểu trả về.

AI có thể tạo code ngắn nhưng vẫn kém hiệu năng.

---

# Kết luận

Phương án B là lựa chọn chính xác vì áp dụng đúng kỹ thuật Iterative Prompting.

Một prompt tối ưu cần:

- Đánh giá kết quả hiện tại.
- Chỉ ra lỗi kỹ thuật.
- Đưa yêu cầu cải thiện cụ thể.

Nhờ đó AI chuyển từ thuật toán đệ quy O(2^N) sang Dynamic Programming O(N), giúp chương trình chạy hiệu quả hơn.