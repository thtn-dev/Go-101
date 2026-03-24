## Tóm tắt: Mảng (Array) trong Go

### 1. Khái niệm cơ bản

- **Định nghĩa:** Mảng là một tập hợp các phần tử có **cùng kiểu dữ liệu** và có **độ dài cố định**.
    
- **Đặc tính của độ dài:** Kích thước của mảng phải được xác định ngay lúc biên dịch (compile time) và là một phần của kiểu dữ liệu. Do đó, mảng `[5]int` và `[10]int` được xem là hai kiểu dữ liệu hoàn toàn khác nhau.
    
- **Chỉ số (Index):** Bắt đầu từ `0`. Khi khai báo, các phần tử tự động được gán giá trị mặc định ("zero-value") của kiểu dữ liệu đó (ví dụ: số nguyên thì mặc định là `0`).
    
- **Tính đột biến (Mutable):** Bạn có thể thay đổi giá trị của các phần tử trong mảng thông qua chỉ số của chúng.
    
- **Lỗi vượt quá giới hạn:** Truy cập vào chỉ số không hợp lệ sẽ gây ra lỗi khi biên dịch hoặc lỗi runtime (còn gọi là _panic_ trong Go).
    

### 2. Bản chất bộ nhớ: Tham trị (Value Type)

- Khác với C/C++, mảng trong Go là một **kiểu tham trị (value type)**, không phải là con trỏ trỏ đến phần tử đầu tiên.
    
- **Hệ quả:** Khi gán một mảng cho một biến mới hoặc truyền mảng vào hàm như một đối số, Go sẽ tạo ra một **bản sao (copy)** lưu trong bộ nhớ. Thay đổi trên bản sao sẽ không ảnh hưởng đến mảng gốc.
    
- **Hàm `new()`:** Khi dùng `var arr2 = new([5]int)`, Go sẽ trả về một **con trỏ** trỏ tới mảng (kiểu `*[5]int`).
    

### 3. Cách khởi tạo mảng (Array Literals)

Có 3 cách phổ biến để khởi tạo mảng khi đã biết trước giá trị:

1. **Chỉ định kích thước cụ thể:** `var arr = [5]int{18, 20, 15, 22, 16}`
    
2. **Để trình biên dịch tự đếm số lượng (dùng `...`):**
    
    `var arrLazy = [...]int{5, 6, 7, 8, 22}`
    
3. **Chỉ định giá trị theo vị trí (`index: value`):**
    
    `var arrKeyValue = [5]string{3: "Chris", 4: "Ron"}`
    

### 4. Vòng lặp với mảng

- Sử dụng vòng lặp `for` cơ bản với biến đếm chạy từ `0` đến `len(arr) - 1`.
    
- Sử dụng vòng lặp `for ... range` để duyệt qua mảng một cách ngắn gọn và tiện lợi hơn.
    

### 5. Tối ưu hóa khi truyền mảng vào hàm

Việc truyền các mảng lớn vào hàm sẽ tiêu tốn nhiều bộ nhớ vì hệ thống phải copy toàn bộ dữ liệu. Có 2 cách để khắc phục:

1. **Truyền con trỏ mảng:** Sử dụng toán tử `&` (ví dụ: `func(&arr)`).
    
2. **Sử dụng Slice (Lát cắt):** Đây là cấu trúc dữ liệu linh hoạt được xây dựng dựa trên mảng và được sử dụng phổ biến nhất trong Go (sẽ được nhắc đến ở các phần sau).
    
