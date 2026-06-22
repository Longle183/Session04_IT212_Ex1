# BÀI 1: Phân tích & Lựa chọn (Thực hành thiết kế Prompt tối ưu hóa mã nguồn)

## Đáp án lựa chọn: B

## Phân tích chi tiết

Phương án B là lựa chọn tối ưu nhất vì đáp ứng đầy đủ 5 thành phần cốt lõi của một Prompt chất lượng cao gồm: **Vai trò (Role), Mục tiêu (Goal), Ngữ cảnh (Context), Ràng buộc (Constraint) và Định dạng đầu ra (Format)**.

### 1. Vai trò (Role)

Prompt xác định rõ:

> "Hãy đóng vai trò là một Java Senior Developer."

Điều này giúp AI tiếp cận bài toán dưới góc nhìn của một lập trình viên Java giàu kinh nghiệm, ưu tiên các nguyên tắc Clean Code, Refactoring và khả năng bảo trì mã nguồn.

### 2. Mục tiêu (Goal)

Prompt nêu rõ nhiệm vụ:

> "Tái cấu trúc logic rẽ nhánh lồng nhau phức tạp của class DiscountService thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)."

AI biết chính xác kỹ thuật cần áp dụng thay vì tự suy đoán cách cải tiến mã nguồn.

### 3. Ngữ cảnh (Context)

Prompt cung cấp bối cảnh đầy đủ:

> "Class DiscountService có logic rẽ nhánh lồng nhau phức tạp."

Điều này giúp AI hiểu rằng mục tiêu chính là cải thiện khả năng đọc hiểu và bảo trì mã nguồn mà không thay đổi chức năng nghiệp vụ.

### 4. Ràng buộc (Constraint)

Prompt đưa ra các ràng buộc rất quan trọng:

- Giữ nguyên logic nghiệp vụ tính chiết khấu.
- Không thay đổi kiểu dữ liệu đầu vào/đầu ra.
- Sử dụng Java 11.

Những ràng buộc này giúp giảm nguy cơ AI tạo ra mã nguồn mới làm thay đổi hành vi của chương trình.

### 5. Định dạng đầu ra (Format)

Prompt yêu cầu:

> "Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

Nhờ đó kết quả trả về có cấu trúc rõ ràng, dễ đánh giá và dễ áp dụng vào dự án thực tế.

---

## Phân tích lý do loại trừ phương án A

### Prompt A

> "Tái cấu trúc code Java trên để nó đẹp hơn."

### Nhược điểm

- Không có Vai trò (Role).
- Không xác định rõ mục tiêu refactor là sử dụng Guard Clauses.
- Không có ràng buộc bảo toàn nghiệp vụ.
- Không có yêu cầu về phiên bản Java.
- Không có định dạng đầu ra cụ thể.

### Nguy cơ

Khái niệm "đẹp hơn" mang tính chủ quan. AI có thể:

- Đổi tên biến.
- Tách phương thức.
- Chuyển sang switch.
- Áp dụng design pattern không cần thiết.

Thậm chí có thể vô tình làm thay đổi logic tính chiết khấu hiện tại.

---

## Phân tích lý do loại trừ phương án C

### Prompt C

> "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

### Nhược điểm

#### 1. Chọn sai kỹ thuật

Java Stream API được thiết kế chủ yếu để xử lý tập dữ liệu như:

- List
- Set
- Collection

Trong khi bài toán này là xử lý điều kiện nghiệp vụ, không phải thao tác trên tập dữ liệu. Vì vậy việc ép sử dụng Stream API là không phù hợp.

#### 2. Mục tiêu "ngắn gọn nhất có thể"

Tối ưu độ ngắn không đồng nghĩa với tối ưu khả năng bảo trì.

Clean Code ưu tiên:

- Dễ đọc
- Dễ hiểu
- Dễ bảo trì

chứ không phải ít dòng nhất.

#### 3. Thiếu ràng buộc nghiệp vụ

Prompt không yêu cầu:

- Giữ nguyên logic cũ.
- Giữ nguyên đầu vào/đầu ra.
- Tương thích Java 11.

Điều này làm tăng nguy cơ AI sinh ra mã nguồn sai nghiệp vụ.

#### 4. Thiếu định dạng đầu ra

Không yêu cầu giải thích hoặc cấu trúc phản hồi cụ thể nên kết quả có thể khó đánh giá.

---

## Kết luận

**Phương án B** là lựa chọn tốt nhất vì chứa đầy đủ:

- **Vai trò (Role):** Java Senior Developer.
- **Mục tiêu (Goal):** Refactor nested conditions thành Guard Clauses.
- **Ngữ cảnh (Context):** Class DiscountService có logic lồng nhau phức tạp.
- **Ràng buộc (Constraint):** Giữ nguyên nghiệp vụ, không đổi kiểu dữ liệu, dùng Java 11.
- **Định dạng (Format):** Trả về mã nguồn Java hoàn chỉnh kèm giải thích tiếng Việt.

Nhờ vậy AI có thể tạo ra kết quả chính xác, dễ bảo trì và ít nguy cơ phát sinh lỗi logic nhất.
