# Khái niệm DSM và Cách đọc

## Khái niệm DSM (Dependency Structure Matrix)

Dependency Structure Matrix (DSM), hay Ma trận Cấu trúc Phụ thuộc, là một công cụ dùng để trực quan hóa và phân tích các phụ thuộc giữa các thành phần trong một dự án phần mềm (như module, package, hoặc class). Trong IntelliJ IDEA Ultimate, DSM được sử dụng để:

- **Xác định phụ thuộc**: Hiển thị mối quan hệ phụ thuộc giữa các thành phần, giúp hiểu cách chúng tương tác.
- **Phát hiện phụ thuộc vòng**: Tìm các phụ thuộc vòng (cyclic dependencies), nơi các thành phần phụ thuộc lẫn nhau, gây khó khăn cho việc bảo trì hoặc module hóa.
- **Hỗ trợ tái cấu trúc**: Giúp đánh giá tác động của thay đổi mã nguồn và chuẩn bị cho việc chuyển sang mô hình module hóa (Java 9+).

DSM được biểu diễn dưới dạng ma trận vuông, với các hàng và cột đại diện cho các thành phần, và các ô trong ma trận cho biết mức độ phụ thuộc giữa chúng.

## Cách đọc DSM

Dưới đây là hướng dẫn chi tiết để đọc và hiểu ma trận DSM trong IntelliJ IDEA:

<img width="1095" height="619" alt="image" src="https://github.com/user-attachments/assets/16529103-3cd2-4631-8e0a-af567f7ee638" />


### 1. Cấu trúc của DSM
- **Hàng và cột**: Mỗi hàng và cột đại diện cho một thành phần (module, package, hoặc class). Thứ tự của chúng giống nhau ở cả hàng và cột.
- **Ô giao nhau**: Giá trị trong ô tại giao điểm của hàng `i` và cột `j` cho biết số lượng phụ thuộc của thành phần `i` vào thành phần `j`. Ví dụ, số 3 nghĩa là thành phần `i` sử dụng 3 thành phần từ `j` (như phương thức, biến).
- **Đường chéo chính**: Các ô trên đường chéo thường là 0 hoặc trống, vì một thành phần không phụ thuộc vào chính nó.

### 2. Ý nghĩa của ma trận
- **Hình dạng tam giác**:
  - Nếu dự án có cấu trúc tốt (ít hoặc không có phụ thuộc vòng), ma trận sẽ có dạng **tam giác dưới** (lower triangular), với hầu hết giá trị khác 0 nằm ở nửa dưới bên trái.
  - Các thành phần được sử dụng nhiều nhất sẽ được IntelliJ IDEA sắp xếp ở dưới cùng của ma trận.
- **Phụ thuộc vòng (Cyclic Dependencies)**:
  - Các ô được tô **màu đỏ** biểu thị phụ thuộc vòng, tức là khi thành phần A phụ thuộc vào B và B cũng phụ thuộc vào A (hoặc chuỗi phụ thuộc vòng phức tạp hơn).
  - Phụ thuộc vòng cần được xử lý để tránh vấn đề khi tái cấu trúc hoặc module hóa.
- **Số trong ô**:
  - Số trong ô biểu thị **số lượng phụ thuộc**. Ví dụ, ô tại hàng `ClassA` và cột `ClassB` có giá trị 2 nghĩa là `ClassA` sử dụng 2 thành phần từ `ClassB`.
  - Ô trống hoặc giá trị 0 cho biết không có phụ thuộc trực tiếp.

### 3. Tương tác với DSM
- **Xem chi tiết phụ thuộc**:
  - Nhấp vào một ô để xem danh sách chi tiết các phụ thuộc (ví dụ: danh sách phương thức hoặc biến được gọi).
  - Sử dụng **Find Usages for Dependencies** (nhấp chuột phải vào ô) để xem mã nguồn liên quan.
- **Giới hạn phạm vi**:
  - Chọn một số hàng/cột và sử dụng **Limit Scope To Selection** để thu hẹp phạm vi phân tích, giúp tập trung vào các thành phần cụ thể.
- **Xử lý phụ thuộc vòng**:
  - Kiểm tra các ô đỏ để xác định các thành phần gây phụ thuộc vòng, sau đó nhấp để xem chi tiết và tái cấu trúc mã nếu cần.

### 4. Mẹo khi đọc DSM
- **Tập trung vào nửa dưới ma trận**: Nếu giá trị chủ yếu nằm ở nửa dưới bên trái, dự án có cấu trúc tốt. Giá trị ở nửa trên cho thấy phụ thuộc ngược, có thể không mong muốn.
- **Ưu tiên ô đỏ**: Xử lý phụ thuộc vòng trước để cải thiện thiết kế dự án.
- **Đánh giá tác động**: Kiểm tra cột của một thành phần để xem nó được bao nhiêu thành phần khác phụ thuộc, giúp dự đoán ảnh hưởng khi thay đổi mã.

### 5. Ví dụ minh họa
Giả sử ma trận DSM với 3 class: `ClassA`, `ClassB`, `ClassC`:

|           | ClassA | ClassB | ClassC |
|-----------|--------|--------|--------|
| **ClassA** | 0      | 2      | 0      |
| **ClassB** | 1      | 0      | 3      |
| **ClassC** | 0      | 1      | 0      |

- **Đọc**:
  - `ClassA` phụ thuộc vào `ClassB` (2 phụ thuộc).
  - `ClassB` phụ thuộc vào `ClassA` (1 phụ thuộc) và `ClassC` (3 phụ thuộc).
  - `ClassC` phụ thuộc vào `ClassB` (1 phụ thuộc).
- **Phụ thuộc vòng**: Có phụ thuộc vòng giữa `ClassA` và `ClassB` (ô `ClassA-ClassB` và `ClassB-ClassA` đều có giá trị). Nếu ô đỏ, cần tái cấu trúc để loại bỏ vòng lặp.
- **Hành động**: Nhấp vào ô `ClassA-ClassB` (giá trị 2) để xem chi tiết, sau đó dùng **Find Usages** để kiểm tra mã nguồn.

### 6. Lợi ích của DSM
- Hiểu rõ cấu trúc phụ thuộc để dự đoán tác động của thay đổi mã.
- Phát hiện và xử lý phụ thuộc vòng để cải thiện thiết kế.
- Chuẩn bị tốt hơn cho việc tái cấu trúc hoặc chuyển sang hệ thống module hóa.