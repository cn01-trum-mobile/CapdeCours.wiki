# MVP Features & Prioritization

## 1. Minimum Viable Product (MVP) Features

Phiên bản **MVP** của ứng dụng **Quản lý Ảnh Chụp Bài Giảng cho Sinh viên** bao gồm 3 tính năng chính:

---

### 1.1. In-app Camera (Chụp ảnh trong ứng dụng)

-   **Mô tả:**

    -   Cho phép sinh viên chụp ảnh trực tiếp ngay trong app thay vì dùng camera mặc định.
    -   Ảnh được lưu thẳng vào hệ thống quản lý riêng của ứng dụng (không lẫn trong gallery mặc định).

-   **Đánh giá**
    -   Đây là **entry point** để bắt đầu trải nghiệm app – nếu không có thì ứng dụng không có giá trị riêng biệt.
    -   Giúp ảnh được lưu vào hệ thống quản lý ngay lập tức, đảm bảo tổ chức đúng luồng xử lý sau này.
    -   Tạo sự tách biệt với việc chụp ảnh thông thường → người dùng hiểu rõ đây là **“app dành cho chụp ảnh bài giảng”** chứ không phải chụp chung chung.

---

### 1.2. Auto Classification (Phân loại ảnh tự động theo TKB)

-   **Mô tả:**
    -   Người dùng đăng nhập thông qua tài khoản Google và tự động đồng bộ dữ liệu thời khóa biểu từ Google Calendar vào ứng dụng.
    -   Ứng dụng tự động phân loại ảnh dựa trên **thời khóa biểu đã nhập**.
    -   Mỗi ảnh được đặt tên theo môn học, ngày học, buổi học.
    -   Ảnh được lưu trong thư mục có tổ chức, ví dụ: `[Môn học]_[Buổi học]_[Thời gian]`.

-   **Đánh giá**
    -   Tính năng này tạo ra **sự khác biệt rõ ràng** so với phân loại thủ công và cả những ứng dụng phân loại ảnh khác trên thị trường: Chỉ cần nhập TKB một lần và chụp.
    -   Tiết kiệm thời gian phân loại, làm cho việc chụp ảnh và phân loại bài giảng gói gọn thành một thao tác chụp bình thường đối với người dùng.

---

### 1.3. Lecture Photo Gallery (Thư viện ảnh chuyên biệt)

-   **Mô tả:**

    -   Thư viện riêng trong ứng dụng hiển thị ảnh đã phân loại sẵn theo môn học/buổi học.
    -   Hỗ trợ duyệt ảnh/ tìm kiếm ảnh theo **môn học** hoặc **ngày chụp**.

-   **Đánh giá**
    -   Giúp người dùng **thấy ngay giá trị của việc phân loại tự động**: ảnh được nhóm gọn gàng, dễ duyệt lại.
    -   Trực quan, dễ sử dụng, phù hợp với hành vi học tập (xem lại theo môn học trước kỳ thi).
    -   Nếu chỉ có phân loại “ngầm” mà không có gallery để hiển thị, người dùng sẽ không cảm nhận rõ lợi ích.

---

## 2. Impact-Effort Prioritization

| Feature                   | Impact | Effort  | Reason for Priority                                                                                                                                                                                                         |
| ------------------------- | ------ | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **In-app Camera**         | High   | Low     | - Impact cao, Effort thấp → dễ triển khai nhờ API camera.<br>- Nếu không có, sinh viên buộc phải import thủ công → mất đi sự tiện lợi mà MVP cần chứng minh.                                                                |
| **Auto Classification**   | High   | Medium  | - Dù effort trung bình nhưng impact cực cao.<br>- Nếu thiếu, app chỉ như “gallery khác” → mất đi USP.<br>- Cần thử nghiệm sớm với người dùng để kiểm chứng giả thuyết nhu cầu phân loại tự động.                            |
| **Lecture Photo Gallery** | High   | Low–Med | - Impact cao, Effort thấp–trung bình, có thể làm UI cơ bản.<br>- Gallery là nơi người dùng tương tác hằng ngày → cần MVP để lấy feedback.<br>- Tạo “wow moment” khi người dùng mở gallery và thấy ảnh được tổ chức rõ ràng. |

---
