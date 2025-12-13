# 📝 MVP Features & Prioritization (Tính năng và Ưu tiên cho MVP)

## 1. Impact–Effort Prioritization (Ưu tiên theo Tác động – Nỗ lực)

Để xác định thứ tự phát triển hợp lý cho phiên bản **Minimum Viable Product (MVP)** của ứng dụng **Quản lý Ảnh Chụp Bài Giảng cho Sinh viên**, nhóm tiến hành đánh giá mức độ **tác động (Impact)** và **nỗ lực cần thiết (Effort)** cho từng tính năng. 
![Impact-Effort Matrix](./images/ImpactEffort%20Matrix%20Whiteboard%20in%20Colorful%20Foundational%20Style.png)

| Feature                            | Impact | Effort  | Reason for Priority                                                                                                                                                                                                                     |
| ---------------------------------- | ------ | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Add Calendar Event**             | High   | Low     | - Cung cấp dữ liệu thời khóa biểu (TKB) cần thiết cho tính năng **phân loại tự động**.<br>- Dễ triển khai với giao diện nhập liệu đơn giản hoặc import cơ bản.<br>- Không phụ thuộc vào API bên ngoài (như Google) giúp giảm rào cản MVP. |
| **In-app Camera**                  | High   | Low     | - Dễ triển khai nhờ API camera.<br>- Nếu không có, sinh viên buộc phải import ảnh thủ công → mất đi sự tiện lợi mà MVP cần chứng minh.                                  |
| **Auto Classification**            | High   | Medium  | - Dù effort trung bình nhưng impact cực cao.<br>- Nếu thiếu, app chỉ như “gallery khác” → mất đi **USP (Unique Selling Point)**.<br>- Cần thử nghiệm sớm để kiểm chứng giả thuyết về nhu cầu phân loại tự động.                            |
| **Lecture Photo Gallery**          | High   | Low     | - Impact cao, Effort thấp–trung bình, có thể triển khai UI cơ bản.<br>- Gallery là nơi người dùng tương tác hằng ngày → cần đưa vào MVP để thu thập phản hồi.<br>- Tạo “wow moment” khi người dùng thấy ảnh được tổ chức gọn gàng. |

**→ Kết luận:** Dựa trên ma trận trên, bốn tính năng được chọn để triển khai trong giai đoạn MVP gồm:  
1. **Add Calendar Event** – nền tảng dữ liệu thời khóa biểu.  
2. **In-app Camera** – điểm khởi đầu trải nghiệm chụp ảnh.  
3. **Auto Classification** – yếu tố tạo khác biệt (USP).  
4. **Lecture Photo Gallery** – nơi thể hiện rõ giá trị của hệ thống.

---

## 2. 🚀 Minimum Viable Product (MVP) Features

Phiên bản **MVP** tập trung vào bốn tính năng nòng cốt giúp **chứng minh giá trị cốt lõi**: chụp – phân loại – tổ chức ảnh bài giảng một cách tự động và thông minh.

---

### 2.1. Add Calendar Event (Thêm sự kiện lịch/thời khóa biểu)

* **Mô tả:**
    * Người dùng nhập hoặc **thêm thủ công các sự kiện lịch/thời khóa biểu** (TKB) môn học vào ứng dụng.
    * Thông tin cần thiết: **Tên môn học**, **Thời gian bắt đầu/kết thúc** buổi học.
    * Dữ liệu TKB này được dùng làm **cơ sở phân loại ảnh tự động**.
* **Đánh giá:**
    * Là **bước nền tảng** để cung cấp thông tin cho tính năng phân loại tự động.
    * Đơn giản hóa MVP bằng cách tránh việc tích hợp API bên ngoài phức tạp ngay từ đầu.

---

### 2.2. In-app Camera (Chụp ảnh trong ứng dụng)

* **Mô tả:**
    * Cho phép sinh viên **chụp ảnh trực tiếp ngay trong app**, thay vì sử dụng camera mặc định.
    * Ảnh được lưu **thẳng vào hệ thống quản lý riêng** của ứng dụng, không lẫn trong thư viện ảnh mặc định của điện thoại. 
* **Đánh giá:**
    * Đây là **entry point** của toàn bộ trải nghiệm.
    * Giúp ảnh được lưu và xử lý đúng luồng, tạo nền tảng cho các bước phân loại sau.

---

### 2.3. Auto Classification (Phân loại ảnh tự động theo TKB)

* **Mô tả:**
    * Ứng dụng **tự động phân loại ảnh** dựa trên thời khóa biểu đã được nhập (so sánh thời gian chụp với TKB).
    * Mỗi ảnh được **đặt tên theo môn học, ngày học, buổi học** và lưu vào thư mục có tổ chức, ví dụ: `[Môn học]_[Buổi học]_[Thời gian]`.
    * Hệ thống sẽ gắn nhãn ảnh ngay sau khi chụp. 
* **Đánh giá:**
    * Là tính năng tạo nên **USP (Unique Selling Point)** của sản phẩm.
    * Biến thao tác chụp ảnh học tập thành quy trình **“chụp là có – không cần sắp xếp”**, đơn giản và thông minh.

---

### 2.4. Lecture Photo Gallery (Thư viện ảnh chuyên biệt)

* **Mô tả:**
    * Thư viện riêng trong ứng dụng hiển thị ảnh **đã được phân loại tự động**.
    * Hỗ trợ **tìm kiếm, duyệt ảnh theo môn học hoặc ngày chụp**, giúp người dùng dễ dàng tra cứu lại tài liệu học. 
* **Đánh giá:**
    * Giúp người dùng **thấy rõ giá trị của phân loại tự động**, không chỉ diễn ra “ngầm”.
    * Cung cấp trải nghiệm trực quan, dễ sử dụng – là nơi tạo ra **ấn tượng đầu tiên về sự “gọn gàng, thông minh”** của ứng dụng.

---

## 3. Tổng kết

Bộ bốn tính năng trên là **nền tảng của MVP**, đảm bảo người dùng:

* Có thể **nhập thời khóa biểu** (dữ liệu nền tảng).  
* **Chụp ảnh bài giảng** trực tiếp trong ứng dụng.  
* Ảnh được **phân loại tự động, có tổ chức**.  
* Và **xem lại nhanh chóng** trong thư viện chuyên biệt.

Nhờ đó, MVP có thể **chứng minh giá trị cốt lõi** của ứng dụng – giúp sinh viên quản lý ảnh học tập **một cách thông minh, tự động và tiện lợi**.  

Đây cũng là cơ sở để mở rộng thêm các tính năng nâng cao trong giai đoạn tiếp theo.