## 1. Phân tích lý do prompt thô dễ bỏ sót lỗi

Prompt thô:

> "Mã này bị lỗi gì?"

Prompt này quá ngắn và thiếu ngữ cảnh nên dễ khiến AI chỉ kiểm tra:

* Lỗi cú pháp (Syntax Error).
* Lỗi biên dịch (Compile Error).
* Các cảnh báo phổ biến.

Trong khi đoạn mã trên:

* Biên dịch thành công.
* Không phát sinh Exception.
* Không có cảnh báo từ trình biên dịch.

Đây là một **lỗi logic (Logic Error)** nên muốn phát hiện cần có dữ liệu kiểm thử cụ thể.

Ví dụ:

```java
int[] arr = {1, 2, 3, 4};
```

Mảng không hề có phần tử trùng lặp.

Tuy nhiên khi chạy:

* `i = 0`
* `j = 0`
* `arr[0] == arr[0]` luôn đúng

Do đó hàm trả về:

```java
1
```

ngay ở lần lặp đầu tiên.

Nguyên nhân gốc rễ là:

```java
for (int j = i; j < arr.length; j++)
```

khiến phần tử tự so sánh với chính nó (`arr[i] == arr[i]`), làm điều kiện luôn đúng và thuật toán mất ý nghĩa.

Vì prompt thô không yêu cầu kiểm thử bằng dữ liệu thực tế, AI có thể kết luận sai rằng mã nguồn hoạt động bình thường hoặc chỉ đưa ra nhận xét rất chung chung.

---

## 2. Nội dung Prompt tối ưu mới thiết kế

Bạn là một Code Auditor chuyên phân tích lỗi logic, đánh giá thuật toán và tối ưu hiệu năng Java.

**Mục tiêu:**
Phân tích đoạn mã dưới đây để tìm lỗi logic, chứng minh lỗi bằng ca kiểm thử cụ thể và đề xuất phiên bản tối ưu hơn.

**Mã nguồn cần phân tích:**

```java
public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        for (int i = 0; i < arr.length; i++) {

            for (int j = i; j < arr.length; j++) {

                if (arr[i] == arr[j]) {

                    return arr[i];

                }

            }

        }

        return null;

    }

}
```

**Ca kiểm thử bắt buộc phải phân tích:**

```java
int[] arr = {1, 2, 3, 4};
```

Kết quả mong đợi:

```java
null
```

Vì mảng không chứa phần tử trùng lặp.

Tuy nhiên chương trình hiện tại lại trả về:

```java
1
```

**Yêu cầu phân tích:**

1. Giải thích từng bước vì sao thuật toán cho kết quả sai.
2. Xác định chính xác dòng mã gây lỗi logic.
3. Phân tích độ phức tạp hiện tại của thuật toán.
4. Đề xuất giải pháp tốt hơn bằng HashSet.
5. Giảm độ phức tạp từ O(N²) xuống O(N).
6. Trả về mã nguồn Java hoàn chỉnh sau khi sửa.

**Định dạng đầu ra:**

* Phân tích lỗi logic.
* Root Cause.
* So sánh độ phức tạp trước và sau khi tối ưu.
* Mã nguồn Java hoàn chỉnh trong khối code markdown.

## 3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        Set<Integer> seen = new HashSet<>();

        for (int number : arr) {

            if (seen.contains(number)) {
                return number;
            }

            seen.add(number);
        }

        return null;
    }

    public static void main(String[] args) {

        int[] arr1 = {1, 2, 3, 4};
        int[] arr2 = {1, 2, 3, 2, 5};

        System.out.println(findDuplicate(arr1)); // null
        System.out.println(findDuplicate(arr2)); // 2
    }
}
```

### Độ phức tạp

| Phiên bản          | Time Complexity | Space Complexity |
| ------------------ | --------------- | ---------------- |
| Vòng lặp lồng nhau | O(N²)           | O(1)             |
| Sử dụng HashSet    | O(N)            | O(N)             |

Giải pháp HashSet giúp phát hiện phần tử xuất hiện lần thứ hai ngay khi duyệt mảng, loại bỏ hoàn toàn vòng lặp lồng nhau và cải thiện hiệu năng đáng kể với dữ liệu lớn.
