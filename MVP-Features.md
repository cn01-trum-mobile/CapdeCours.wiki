# MVP Features & Prioritization

## 1. Impact–Effort Prioritization

Để xác định thứ tự phát triển hợp lý cho phiên bản **Minimum Viable Product (MVP)** của ứng dụng **Quản lý Ảnh Chụp Bài Giảng cho Sinh viên**, nhóm tiến hành **đánh giá mức độ tác động (Impact)** và **nỗ lực cần thiết (Effort)** cho từng tính năng.
<img width="100%" height="auto" alt="Matrix" src="https://github.com/user-attachments/assets/1dc190d4-cea1-4528-ab9b-9897c2f32438" />

Sau khi xem xét, nhóm nhận thấy có 4 tính năng phù hợp để ưu tiên hiện thực ở giai đoạn MVP như sau:

| Feature                            | Impact | Effort  | Reason for Priority                                                                                                                                                                                                                     |
| ---------------------------------- | ------ | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Login & Google Calendar Sync**   | High   | Low     | - Là bước khởi đầu để truy cập ứng dụng và đồng bộ dữ liệu TKB.<br>- Cần thiết cho tính năng phân loại tự động.<br>- Dễ triển khai với Google OAuth 2.0 và API Calendar.                                                               |
| **In-app Camera**                  | High   | Low     | - Dễ triển khai nhờ API camera.<br>- Nếu không có, sinh viên buộc phải import ảnh thủ công → mất đi sự tiện lợi mà MVP cần chứng minh.                                  |
| **Auto Classification**            | High   | Medium  | - Dù effort trung bình nhưng impact cực cao.<br>- Nếu thiếu, app chỉ như “gallery khác” → mất đi USP (Unique Selling Point).<br>- Cần thử nghiệm sớm để kiểm chứng giả thuyết về nhu cầu phân loại tự động.                            |
| **Lecture Photo Gallery**          | High   | Low     | - Impact cao, Effort thấp–trung bình, có thể triển khai UI cơ bản.<br>- Gallery là nơi người dùng tương tác hằng ngày → cần đưa vào MVP để thu thập phản hồi.<br>- Tạo “wow moment” khi người dùng thấy ảnh được tổ chức gọn gàng. |

**→ Kết luận:** Dựa trên ma trận trên, bốn tính năng được chọn để triển khai trong giai đoạn MVP gồm:  
1. **Login & Google Calendar Sync** – nền tảng cho việc đồng bộ dữ liệu thời khóa biểu.  
2. **In-app Camera** – điểm khởi đầu trải nghiệm.  
3. **Auto Classification** – yếu tố tạo khác biệt.  
4. **Lecture Photo Gallery** – nơi thể hiện rõ giá trị của hệ thống.

---

## 2. Minimum Viable Product (MVP) Features

Phiên bản **MVP** tập trung vào bốn tính năng nòng cốt giúp **chứng minh giá trị cốt lõi**: chụp – phân loại – tổ chức ảnh bài giảng một cách tự động và thông minh.

---

### 2.1. Login & Google Calendar Sync (Đăng nhập và đồng bộ thời khóa biểu)

- **Mô tả:**
  - Người dùng đăng nhập bằng **tài khoản Google** thông qua **OAuth 2.0**.
  - Sau khi đăng nhập, hệ thống tự động **đồng bộ thời khóa biểu (TKB)** từ **Google Calendar** về ứng dụng.
  - Dữ liệu này được dùng làm **cơ sở phân loại ảnh tự động**.

- **Đánh giá:**
  - Là **bước nền tảng** của toàn bộ luồng sử dụng app.
  - Đảm bảo mỗi người dùng có TKB riêng, phục vụ cho việc phân loại chính xác.
  - Tăng độ tin cậy và tính cá nhân hóa của ứng dụng.

---

### 2.2. In-app Camera (Chụp ảnh trong ứng dụng)

- **Mô tả:**
  - Cho phép sinh viên **chụp ảnh trực tiếp ngay trong app**, thay vì sử dụng camera mặc định.
  - Ảnh được lưu **thẳng vào hệ thống quản lý riêng** của ứng dụng, không lẫn trong thư viện ảnh mặc định của điện thoại.

- **Đánh giá:**
  - Đây là **entry point** của toàn bộ trải nghiệm – nếu không có, ứng dụng mất đi giá trị riêng biệt.
  - Giúp ảnh được lưu và xử lý đúng luồng, tạo nền tảng cho các bước phân loại sau.
  - Tách biệt hoàn toàn với chụp ảnh thông thường → người dùng hiểu đây là **ứng dụng dành cho bài giảng**, không phải camera phổ thông.

---

### 2.3. Auto Classification (Phân loại ảnh tự động theo TKB)

- **Mô tả:**
  - Ứng dụng **tự động phân loại ảnh** dựa trên thời khóa biểu đã đồng bộ.
  - Mỗi ảnh được **đặt tên theo môn học, ngày học, buổi học** và lưu vào thư mục có tổ chức, ví dụ:
    ```
    [Môn học]_[Buổi học]_[Thời gian]
    ```
  - Hệ thống sẽ gắn nhãn ảnh ngay sau khi chụp.

- **Đánh giá:**
  - Là tính năng tạo nên **USP (Unique Selling Point)** của sản phẩm.
  - Giúp sinh viên tiết kiệm thời gian và công sức so với việc phân loại thủ công.
  - Biến thao tác chụp ảnh học tập thành quy trình **“chụp là có – không cần sắp xếp”**, đơn giản và thông minh.

---

### 2.4. Lecture Photo Gallery (Thư viện ảnh chuyên biệt)

- **Mô tả:**
  - Thư viện riêng trong ứng dụng hiển thị ảnh **đã được phân loại tự động**.
  - Hỗ trợ **tìm kiếm, duyệt ảnh theo môn học hoặc ngày chụp**, giúp người dùng dễ dàng tra cứu lại tài liệu học.

- **Đánh giá:**
  - Giúp người dùng **thấy rõ giá trị của phân loại tự động**, không chỉ diễn ra “ngầm”.
  - Cung cấp trải nghiệm trực quan, dễ sử dụng – phù hợp với nhu cầu ôn tập theo môn trước kỳ thi.
  - Là nơi tạo ra **ấn tượng đầu tiên về sự “gọn gàng, thông minh”** của ứng dụng.

---

## 3. Tổng kết

Bộ bốn tính năng trên là **nền tảng của MVP**, đảm bảo người dùng:

- Có thể **đăng nhập và đồng bộ thời khóa biểu** dễ dàng.  
- **Chụp ảnh bài giảng** trực tiếp trong ứng dụng.  
- Ảnh được **phân loại tự động, có tổ chức**.  
- Và **xem lại nhanh chóng** trong thư viện chuyên biệt.

Nhờ đó, MVP có thể **chứng minh giá trị cốt lõi** của ứng dụng – giúp sinh viên quản lý ảnh học tập **một cách thông minh, tự động và tiện lợi**.  
Đây cũng là cơ sở để mở rộng thêm các tính năng nâng cao trong giai đoạn tiếp theo như:
- Thêm ảnh từ bên ngoài, phân loại thủ công theo mong muốn.
- Nhắc nhở người dùng phân loại ảnh chưa gắn nhãn.
- Xóa ảnh trùng, mờ.
- Ghi chú trên ảnh.
- Chia sẻ ảnh theo nhóm học.

---
