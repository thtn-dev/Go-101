## Tóm tắt: Slice trong Go

### 1. Khái niệm cơ bản về Slice

- **Định nghĩa:** Slice là một tham chiếu động (dynamic reference) trỏ đến một đoạn liên tiếp của một mảng (mảng ẩn - underlying array). Nó giống như một "cửa sổ" có thể thay đổi kích thước nhìn vào mảng đó.
    
- **Hiệu suất:** Vì là tham chiếu, slice không tốn thêm nhiều bộ nhớ và hiệu quả hơn mảng nên được sử dụng rất phổ biến trong Go.
    
- **Cấu trúc bộ nhớ của Slice gồm 3 phần:**
    
    1. **Con trỏ (Pointer):** Trỏ tới phần tử đầu tiên của mảng mà slice tham chiếu đến.
        
    2. **Chiều dài (`len`):** Số lượng phần tử hiện có trong slice.
        
    3. **Sức chứa (`cap`):** Chiều dài tối đa mà slice có thể mở rộng (tính từ phần tử bắt đầu của slice đến cuối mảng ẩn).
        
    
    - _Quy tắc:_ `0 <= len(slice) <= cap(slice)`
        

### 2. Cách khởi tạo và cắt mảng (Slicing)

Bạn có thể tạo slice từ một mảng có sẵn bằng cú pháp `mảng[start:end]` (lấy từ chỉ số `start` đến `end - 1`).

Go

```
// Khởi tạo một mảng
arr := [6]int{0, 1, 2, 3, 4, 5}

// 1. Tạo slice từ mảng
slice1 := arr[2:5] // Lấy các phần tử ở index 2, 3, 4 -> [2, 3, 4]

// 2. Các cách viết tắt:
slice2 := arr[:]   // Lấy toàn bộ mảng -> [0, 1, 2, 3, 4, 5]
slice3 := arr[2:]  // Lấy từ index 2 đến hết -> [2, 3, 4, 5]
slice4 := arr[:3]  // Lấy từ đầu đến index 2 -> [0, 1, 2]

// 3. Khởi tạo slice trực tiếp (không cần khai báo kích thước)
s := []int{1, 2, 3} 
```

_Lưu ý:_ Nếu bạn thay đổi phần tử trong slice, phần tử tương ứng trong mảng gốc cũng sẽ thay đổi vì chúng chia sẻ chung vùng nhớ.

### 3. Khởi tạo Slice với hàm `make()`

Khi bạn chưa có mảng sẵn hoặc muốn chủ động cấp phát vùng nhớ, hãy dùng hàm `make()`.

Go

```
// make([]kiểu_dữ_liệu, chiều_dài, sức_chứa_tuỳ_chọn)

// Tạo slice có len = 10, cap = 10
s1 := make([]int, 10) 

// Tạo slice có len = 10, nhưng cap = 50 (chuẩn bị sẵn bộ nhớ dự phòng)
s2 := make([]int, 10, 50) 
```

### 4. Phân biệt `new()` và `make()` trong Go

Đây là hai hàm dễ gây nhầm lẫn vì đều dùng để cấp phát bộ nhớ trên Heap:

- **`new(T)`:** Cấp phát bộ nhớ trống (zeroed storage), trả về **con trỏ** `*T`. Dùng cho các kiểu tham trị (value types) như array, struct.
    
- **`make(T)`:** Khởi tạo bộ nhớ và cấu trúc bên trong, trả về **giá trị** kiểu `T`. **Chỉ dùng** cho 3 kiểu tham chiếu (reference types) là: _slice, map, và channel_.
    

### 5. Truyền Slice vào hàm

Khi cần thao tác với mảng trong hàm, bạn nên truyền Slice thay vì Mảng. Truyền mảng sẽ copy toàn bộ dữ liệu (rất tốn bộ nhớ), trong khi truyền slice chỉ copy cấu trúc tham chiếu nhỏ gọn.

Go

```
// Hàm nhận vào một slice
func sum(a []int) int {
    total := 0
    for _, v := range a {
        total += v
    }
    return total
}

func main() {
    arr := [5]int{1, 2, 3, 4, 5}
    // Chỉ cần truyền arr[:] để chuyển mảng thành slice một cách tối ưu
    result := sum(arr[:]) 
}
```

### 6. Slice Đa Chiều (Multidimensional Slices)

Khác với mảng 2D thường có dạng hình chữ nhật cố định, Slice 2D (slice chứa các slice) có thể lởm chởm (chiều dài các hàng khác nhau) và mở rộng linh hoạt.

Go

```
// Khởi tạo một slice 2 chiều (slice chứa các slice int)
values := [][]int{}

row1 := []int{1, 2, 3}
row2 := []int{4, 5} // Hàng này ngắn hơn hàng trên vẫn hợp lệ

// Thêm các hàng vào slice 2 chiều
values = append(values, row1)
values = append(values, row2)

// Truy cập phần tử: values[0][0] sẽ trả về 1
```

---
## Tóm tắt: Gói `bytes` và Byte Slices trong Go

### 1. Tổng quan về gói `bytes`

- Slices của các byte (`[]byte`) được sử dụng rất thường xuyên trong Go. Do đó, Go cung cấp sẵn gói `bytes` chứa các hàm chuyên dụng để thao tác với kiểu dữ liệu này.
    
- Gói `bytes` có chức năng và cách sử dụng rất giống với gói `strings`.
    

### 2. Kiểu dữ liệu `Buffer`

Điểm nổi bật nhất trong gói `bytes` là kiểu `Buffer`. Đây là một bộ đệm chứa các byte có **kích thước thay đổi linh hoạt**, đi kèm với các phương thức `Read` (đọc) và `Write` (ghi). Nó cực kỳ hữu ích khi bạn cần đọc/ghi một lượng dữ liệu (byte) mà chưa biết trước kích thước.

### 3. Các cách khởi tạo `Buffer`

Bạn có 3 cách phổ biến để tạo một bộ đệm:

Go

```
import "bytes"

// Cách 1: Khởi tạo dưới dạng giá trị (Value)
var buffer1 bytes.Buffer

// Cách 2: Khởi tạo dưới dạng con trỏ (Pointer) dùng hàm new()
var buffer2 *bytes.Buffer = new(bytes.Buffer)

// Cách 3: Khởi tạo từ một byte slice có sẵn (thường dùng để Đọc dữ liệu từ slice đó)
buf := []byte("Dữ liệu ban đầu")
buffer3 := bytes.NewBuffer(buf) 
```

### 4. Ghi dữ liệu vào Buffer

Bạn có thể dễ dàng ghi thêm các chuỗi hoặc byte vào buffer đang có và xuất nó ra thành một chuỗi hoàn chỉnh.

**Ví dụ:**

Go

```
package main

import (
	"bytes"
	"fmt"
)

func main() {
	var b bytes.Buffer // Khởi tạo một buffer rỗng

	// Ghi các chuỗi vào buffer
	b.WriteString("ABC")
	b.WriteString("DEF")

	// In ra nội dung của buffer (sẽ là "ABCDEF")
	fmt.Println(b.String())

	// Ghi thêm dữ liệu
	b.WriteString("[DONE]")

	// Kết quả cuối cùng
	fmt.Println(b.String()) // In ra: "ABCDEF[DONE]"
}
```

### 5. Nối chuỗi tối ưu (Concatenating strings)

Thay vì dùng toán tử `+=` để nối nhiều chuỗi lại với nhau (điều này rất ngốn CPU và bộ nhớ vì mỗi lần `+=` Go lại phải tạo ra một chuỗi mới), bạn nên dùng `bytes.Buffer`. Cách hoạt động này tương tự như lớp `StringBuilder` trong ngôn ngữ Java.

**Ví dụ về nối chuỗi hiệu suất cao:**

Go

```
var buffer bytes.Buffer

// Giả sử ta có một vòng lặp liên tục nhận các chuỗi mới
for i := 1; i <= 3; i++ {
    s := fmt.Sprintf("Chuỗi thứ %d | ", i)
    // Dùng WriteString để đẩy chuỗi vào bộ đệm thay vì dùng toán tử +=
    buffer.WriteString(s)
}

// Chuyển toàn bộ bộ đệm thành string một lần duy nhất ở cuối
fmt.Print(buffer.String(), "\n") 
// Kết quả: Chuỗi thứ 1 | Chuỗi thứ 2 | Chuỗi thứ 3 |
```

---
## Tóm tắt: Cấu trúc vòng lặp for-range trong Go

### 1. Cú pháp và Khái niệm cơ bản

Vòng lặp `for-range` là cách ngắn gọn và an toàn nhất để duyệt qua các phần tử của Mảng (Array) hoặc Lát cắt (Slice) trong Go.

Mỗi lần lặp, `range` sẽ trả về **hai giá trị**:

1. **Index (`ix`):** Chỉ số (vị trí) của phần tử hiện tại.
    
2. **Value (`value`):** Bản sao giá trị của phần tử tại vị trí đó.
    

**Ví dụ cơ bản:**

Go

```
slice1 := []int{10, 20, 30, 40}

// Duyệt qua slice: lấy cả vị trí (ix) và giá trị (val)
for ix, val := range slice1 {
    fmt.Printf("Vị trí %d có giá trị là %d\n", ix, val)
}
```

### 2. Lưu ý cực kỳ quan trọng về "Value"

Biến `value` trả về từ `range` chỉ là một **bản sao (copy)** của phần tử gốc. Nó là một biến cục bộ chỉ tồn tại trong thân vòng lặp.

- **Hệ quả:** Bạn **KHÔNG THỂ** thay đổi giá trị của mảng/slice gốc bằng cách gán giá trị mới cho biến `value` này.
    

### 3. Cách thay đổi phần tử trong mảng/slice

Nếu mục đích của bạn là sửa đổi dữ liệu gốc, bạn phải gọi trực tiếp mảng/slice cùng với **Index (`ix`)**.

**Ví dụ sửa đổi dữ liệu:**

Go

```
seasons := []string{"Spring", "Summer", "Autumn", "Winter"}

// Cập nhật tất cả các mùa thành chữ IN HOA
for ix, _ := range seasons {
    // Phải dùng seasons[ix] để gán giá trị mới
    seasons[ix] = strings.ToUpper(seasons[ix]) 
}

// Kết quả mảng gốc sẽ bị đổi thành: ["SPRING", "SUMMER", "AUTUMN", "WINTER"]
```

### 4. Bỏ qua giá trị không cần thiết với `_` (Blank Identifier)

Go bắt buộc bạn phải sử dụng mọi biến đã khai báo. Nếu bạn chỉ cần lấy Value (bỏ qua Index) hoặc ngược lại, hãy dùng dấu gạch dưới `_` để báo cho Go biết bạn muốn bỏ qua nó.

**Ví dụ chỉ lấy giá trị (bỏ qua Index):**

Go

```
seasons := []string{"Spring", "Summer", "Autumn", "Winter"}

for _, season := range seasons {
    fmt.Println(season) // Chỉ in ra tên mùa, không quan tâm vị trí
}
```

### 5. Lặp qua Slice đa chiều (Ma trận)

Với các cấu trúc dữ liệu 2D (như ma trận hoặc lưới), bạn có thể lồng các vòng lặp `for-range` vào nhau. Vòng lặp ngoài duyệt qua các hàng, vòng lặp trong duyệt qua các cột.

**Ví dụ duyệt mảng 2 chiều:**

Go

```
// Tạo một mảng 2 chiều: 2 hàng, 2 cột
var screen [2][2]int 
value := 0

// Vòng lặp ngoài duyệt qua từng hàng
for row := range screen {
    // Vòng lặp trong duyệt qua từng cột của hàng đó
    for col := range screen[row] {
        screen[row][col] = value // Gán giá trị vào ô [hàng][cột]
        value++
    }
}
// Kết quả mảng screen sẽ là: [[0, 1], [2, 3]]
```

---
### 1. Kỹ thuật Reslicing (Cắt lại Slice)

_Reslicing là thao tác thay đổi chiều dài (`length`) của một slice hiện tại, miễn là không vượt quá sức chứa (`capacity`) của mảng ẩn bên dưới._

**Ví dụ 1: Tăng dần chiều dài slice trong vòng lặp**

Go

```
package main
import "fmt"

func main() {
    // Tạo slice có chiều dài 0, sức chứa 10
    slice1 := make([]int, 0, 10) 
    
    for i := 0; i < cap(slice1); i++ {
        // Reslicing: Mở rộng chiều dài của slice thêm 1 sau mỗi lần lặp
        slice1 = slice1[0 : i+1] 
        slice1[i] = i // Gán giá trị vào phần tử mới
        
        fmt.Printf("Chiều dài của slice là %d\n", len(slice1))
    }
    
    // Kết quả slice1 sẽ là: [0 1 2 3 4 5 6 7 8 9]
}
```

**Ví dụ 2: Reslice để mở rộng từ một mảng có sẵn**

Go

```
package main

func main() {
    var ar = [10]int{0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
    
    // Cắt mảng ar từ vị trí số 5 đến số 6
    var a = ar[5:7] 
    // Lúc này a = [5, 6]. Chiều dài = 2, Sức chứa = 5 (tính từ số 5 đến hết mảng ar)
    
    // Reslicing: Mở rộng slice a ra thêm
    a = a[0:4] 
    // Lúc này a = [5, 6, 7, 8]. Chiều dài = 4, Sức chứa = 5
}
```

---

### 2. Hàm `copy` (Sao chép Slice)

_Dùng để chép dữ liệu từ slice nguồn sang slice đích. Số lượng phần tử chép được sẽ phụ thuộc vào chiều dài của slice nào ngắn hơn._

**Ví dụ từ tài liệu:**

Go

```
package main
import "fmt"

func main() {
    sl_from := []int{1, 2, 3}
    sl_to := make([]int, 10) // sl_to ban đầu khởi tạo là [0 0 0 0 0 0 0 0 0 0]

    // Copy toàn bộ dữ liệu từ sl_from sang sl_to
    n := copy(sl_to, sl_from) 

    fmt.Println(sl_to) // In ra: [1 2 3 0 0 0 0 0 0 0]
    fmt.Printf("Số phần tử được copy: %d\n", n) // In ra: 3 (do sl_from chỉ có 3 phần tử)
}
```

---

### 3. Hàm `append` (Thêm phần tử vào Slice)

_Dùng để nối thêm giá trị vào cuối slice. Nếu slice hết chỗ (`capacity`), hàm sẽ tự động cấp phát một vùng nhớ mới đủ lớn để chứa cả dữ liệu cũ lẫn mới._

**Ví dụ từ tài liệu:**

Go

```
package main
import "fmt"

func main() {
    sl3 := []int{1, 2, 3}
    
    // Nối thêm các số 4, 5, 6 vào đuôi của sl3
    sl3 = append(sl3, 4, 5, 6)
    
    fmt.Println(sl3) // Kết quả sẽ in ra: [1 2 3 4 5 6]
}
```

---
## Ứng dụng Strings, Arrays và Slices trong Go

### 1. Chuyển đổi String thành Slice (Bytes hoặc Runes)

Chuỗi (String) trong Go thực chất là một mảng các byte (thường được mã hóa theo chuẩn UTF-8). Tuy nhiên, vì các ký tự Unicode có thể chiếm nhiều hơn 1 byte (từ 1 đến 4 byte), Go cung cấp hai cách chuyển đổi chuỗi tùy theo mục đích:

- **Chuyển thành Byte Slice (`[]byte`):** Thích hợp khi bạn muốn xử lý dữ liệu thô (raw data) hoặc ASCII.
    
    Go
    
    ```
    s := "Hello"
    c := []byte(s) // c = [72 101 108 108 111]
    ```
    
- **Chuyển thành Rune Slice (`[]rune`):** Bắt buộc dùng khi chuỗi có chứa các ký tự Unicode/UTF-8 (như tiếng Việt, emoji) để đảm bảo đếm và xử lý đúng số lượng ký tự.
    
    Go
    
    ```
    s := "Chào"
    r := []rune(s) 
    fmt.Println(len(r)) // Trả về 4 (đúng số lượng ký tự)
    ```
    

### 2. Sửa đổi Chuỗi (Tính Bất biến - Immutability)

Trong Go, **chuỗi là bất biến (immutable)**. Bạn không thể thay đổi trực tiếp một ký tự trong chuỗi (ví dụ: `str[0] = 'A'` sẽ báo lỗi).

Để sửa đổi chuỗi, bạn phải làm theo 3 bước:

1. Chuyển chuỗi thành `[]byte` (hoặc `[]rune`).
    
2. Sửa đổi các phần tử trên slice.
    
3. Ép kiểu slice đó trở lại thành `string`.
    

Go

```
s := "hello"
c := []byte(s)   // 1. Chuyển thành byte slice
c[0] = 'c'       // 2. Thay chữ 'h' thành 'c'
s2 := string(c)  // 3. Chuyển lại thành chuỗi -> "cello"
```

### 3. Tìm kiếm và Sắp xếp (Package `sort`)

Go cung cấp thư viện chuẩn `sort` để hỗ trợ sắp xếp và tìm kiếm nhị phân trên các slice.

- **Sắp xếp:**
    
    Go
    
    ```
    import "sort"
    
    arr := []int{5, 2, 9, 1}
    sort.Ints(arr) // arr trở thành [1, 2, 5, 9]
    ```
    
- **Tìm kiếm (Binary Search):** _Lưu ý: Slice BẮT BUỘC phải được sắp xếp trước khi tìm kiếm._
    
    Go
    
    ```
    // Trả về chỉ số của số 5 trong mảng arr (đã sắp xếp)
    index := sort.SearchInts(arr, 5) 
    ```
    

### 4. Mô phỏng các thao tác nâng cao bằng `append`

Hàm `append` cực kỳ linh hoạt và có thể được dùng để mô phỏng hầu hết các thao tác cấu trúc dữ liệu cơ bản trên Slice:

- **Nối 2 slice:** `a = append(a, b...)`
    
- **Xóa 1 phần tử tại vị trí `i`:** `a = append(a[:i], a[i+1:]...)`
    
- **Cắt bỏ đoạn từ `i` đến `j`:** `a = append(a[:i], a[j:]...)`
    
- **Chèn 1 phần tử `x` vào vị trí `i`:** `a = append(a[:i], append([]T{x}, a[i:]...)...)`
    
- **Pop (Lấy ra và xóa phần tử cuối cùng):** `x, a = a[len(a)-1], a[:len(a)-1]`
    

### 5. Slice và Thu gom rác (Garbage Collection)

**Đây là một lỗi rò rỉ bộ nhớ (memory leak) rất phổ biến trong Go!** Vì Slice chỉ là một tham chiếu (pointer) trỏ đến mảng ẩn (underlying array), nên chừng nào Slice đó còn tồn tại, toàn bộ mảng ẩn khổng lồ kia sẽ không bị bộ thu gom rác (Garbage Collector - GC) dọn dẹp, ngay cả khi Slice chỉ sử dụng một phần rất nhỏ của mảng.

- **Vấn đề:** Đọc một tệp lớn 10MB vào bộ nhớ, dùng Slice trỏ tới 1KB dữ liệu trong tệp đó rồi trả về. Kết quả: Toàn bộ 10MB bị giữ lại trong RAM.
    
- **Cách khắc phục:** Đừng trả về Slice cắt trực tiếp từ mảng lớn. Hãy **copy** phần dữ liệu cần thiết sang một Slice hoàn toàn mới để GC có thể giải phóng mảng lớn ban đầu.
    

Go

```
// Cách an toàn:
b := layDuLieuTuFileLon() // Mảng lớn
duLieuCanThiet := catMotPhan(b)

// Tạo slice mới và copy dữ liệu sang để giải phóng mảng lớn b
c := make([]byte, len(duLieuCanThiet))
copy(c, duLieuCanThiet) 

return c // Trả về slice c (tham chiếu đến mảng nhỏ mới tạo)
```

---
## Bổ sung Nâng cao: Các cạm bẫy (Gotchas) và Kỹ thuật thực chiến với Slice

### 1. Cơ chế tăng trưởng (Growth Strategy) và Cấp phát bộ nhớ

Một điểm rất hay bị hiểu nhầm là cách hàm `append` xử lý bộ nhớ. Khi bạn `append` một phần tử làm **vượt quá `capacity`** hiện tại, Go sẽ không chỉ cấp phát thêm 1 ô nhớ. Nó sẽ tự động tạo ra một mảng ẩn (backing array) hoàn toàn mới và lớn hơn (thường là nhân đôi với slice nhỏ, hoặc tăng theo hệ số ~1.25 với slice lớn), sau đó copy dữ liệu cũ sang.

**Hệ quả cực kỳ quan trọng:** Sau khi mảng mới được tạo, slice gốc và slice mới **không còn chia sẻ chung bộ nhớ** nữa.

Go

```
s1 := []int{1, 2, 3} // len = 3, cap = 3
s2 := append(s1, 4)  // Vượt capacity -> s2 trỏ đến một mảng HOÀN TOÀN MỚI

// Thay đổi s2 không còn ảnh hưởng đến s1
s2[0] = 99
fmt.Println(s1) // Kết quả: [1 2 3] (s1 vẫn nguyên vẹn)
fmt.Println(s2) // Kết quả: [99 2 3 4]
```

### 2. Cạm bẫy chia sẻ bộ nhớ (Slice Aliasing)

Ngược lại với trường hợp trên, nếu bạn tạo nhiều slice từ cùng một mảng (hoặc cắt từ một slice khác) mà không làm thay đổi `capacity`, chúng sẽ **dùng chung một vùng nhớ**. Thay đổi dữ liệu qua slice này sẽ làm biến dạng dữ liệu của slice kia.

Go

```
a := []int{1, 2, 3, 4, 5}
b := a[1:3] // b = [2, 3]. Lúc này b và a ĐANG CHUNG MỘT MẢNG ẨN

b[0] = 99 // Thay đổi phần tử đầu tiên của b (chính là a[1])

fmt.Println(a) // CẢNH BÁO: a bị đổi thành [1 99 3 4 5]!
```

### 3. Bug kinh điển: `append` vào Sub-slice gây ghi đè dữ liệu

Đây là hệ quả nguy hiểm nhất từ hai quy tắc trên. Khi bạn `append` vào một sub-slice vẫn còn dư `capacity`, Go sẽ không tạo mảng mới mà điền thẳng giá trị mới vào mảng ẩn gốc, vô tình **ghi đè** lên dữ liệu đang có của slice cha.

Go

```
a := []int{1, 2, 3, 4, 5}
b := a[:3] // b = [1, 2, 3]. Lưu ý: len(b) = 3, NHƯNG cap(b) = 5

// Vì b vẫn còn cap (chứa được thêm 2 phần tử), append sẽ điền thẳng vào ô tiếp theo của mảng gốc
b = append(b, 99) 

fmt.Println(a) // CẢNH BÁO: a trở thành [1 2 3 99 5] — a[3] đã bị ghi đè!
```

**Cách phòng tránh - Cú pháp 3-index (Full slice expression):**

Để ngăn việc sub-slice chạm vào vùng dữ liệu không thuộc về nó, hãy giới hạn `capacity` ngay khi cắt bằng cú pháp `mảng[low:high:max]`.

Go

```
a := []int{1, 2, 3, 4, 5}
b := a[:3:3] // len=3, cap=3. Ép capacity của b chỉ bằng 3.

// Lúc này b đã hết cap. append sẽ BUỘC phải tạo mảng mới, bảo toàn mảng a gốc.
b = append(b, 99) 
```

### 4. Cạm bẫy với `for-range` và Slice chứa Struct

Như đã học ở phần trước, biến `value` trong vòng lặp `for-range` là một **bản copy**. Nếu Slice của bạn chứa các Struct, việc thay đổi thuộc tính trên bản copy này hoàn toàn vô nghĩa đối với mảng gốc.

Go

```
type User struct{ Name string }
users := []User{{"Alice"}, {"Bob"}}

// CÁCH SAI:
for _, u := range users {
    u.Name = "X" // Vô hiệu! u chỉ là biến cục bộ copy ra từ slice
}
// Kết quả users vẫn là: [{Alice} {Bob}]

// CÁCH ĐÚNG: Truy cập trực tiếp qua index
for i := range users {
    users[i].Name = "X" 
}
// Kết quả users: [{X} {X}]
```

### 5. Nil Slice và Empty Slice (Slice rỗng)

Việc khai báo Slice chưa khởi tạo và Slice rỗng nhìn qua thì giống nhau (đều có `len == 0`), nhưng chúng khác biệt về bản chất bộ nhớ và ảnh hưởng lớn khi làm việc với thư viện bên ngoài (như JSON).

Go

```
var a []int          // nil slice:   a == nil (True),  len = 0
b := []int{}         // empty slice: b == nil (False), len = 0
c := make([]int, 0)  // empty slice: giống b

// Cạm bẫy khi chuyển sang JSON:
jsonA, _ := json.Marshal(a) // Trả về chuỗi: "null"
jsonB, _ := json.Marshal(b) // Trả về mảng rỗng: "[]"
```

### 6. Cập nhật mới: Gói thư viện chuẩn `slices` (Go 1.21+)

Từ phiên bản Go 1.21, bạn không cần phải viết tay các thao tác thủ công (như tìm kiếm, xóa, đảo ngược) bằng `append` nữa. Thư viện chuẩn đã tích hợp gói `slices` hỗ trợ Generic (tương thích mọi kiểu dữ liệu) cực kỳ tiện dụng.

Go

```
import "slices"

s := []int{3, 1, 4, 1, 5}

slices.Sort(s)               // Sắp xếp: [1, 1, 3, 4, 5]
found := slices.Contains(s, 4) // Trả về true
idx := slices.Index(s, 4)      // Trả về vị trí (index) của số 4
slices.Reverse(s)            // Đảo ngược mảng

// Xóa phần tử từ index 1 đến trước index 3 (gọn gàng hơn dùng append)
s = slices.Delete(s, 1, 3)    
```

---

