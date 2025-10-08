# User Flows

## 1. Đăng nhập 🌐

**Mục tiêu:**  
Cho phép người dùng đăng nhập bằng tài khoản Google để đồng bộ dữ liệu và cấp quyền truy cập Google Calendar.

<p align="center">
<img width="80%" alt="Login" src="https://github.com/user-attachments/assets/596db549-ac00-4c85-b125-ee43834b26fe" />
</p>

**Luồng chi tiết:**

1. Nếu chưa thực hiện đăng nhập, người dùng được chuyển đến **màn hình đăng nhập**.
2. Người dùng ấn vào nút **"Đăng nhập"**.
3. Hệ thống chuyển hướng đến trang **Google OAuth**.
4. Người dùng đăng nhập tài khoản Google của mình.
5. Google hiển thị hộp thoại **xin cấp quyền truy cập Calendar**.
6. Người dùng chọn **"Đồng ý" (Grant access)** hoặc **"Từ chối"**.
    - Nếu **Đồng ý**: Hệ thống nhận token truy cập và lưu thông tin đăng nhập.
    - Nếu **Từ chối**: Hệ thống thông báo lỗi và quay lại màn hình đăng nhập.
7. Sau khi đăng nhập thành công, người dùng được chuyển đến **màn hình chính**.

---

## 2. Luồng Chụp ảnh & Phân loại 📸

**Mục tiêu:**  
Cho phép người dùng chụp ảnh, hệ thống phân loại ảnh theo lịch học (từ Google Calendar) và lưu lại kết quả.

<p align="center">
<img width="75%" alt="Photo_taking" src="https://github.com/user-attachments/assets/90194e57-acd8-4500-85cf-f61006ac1bdb" />
</p>

**Luồng chi tiết:**

1. Người dùng truy cập **màn hình chụp ảnh**.  
2. Nhấn nút **"Chụp ảnh"**.  
3. Ảnh được **lưu tạm thời** trong hệ thống.  
4. Ứng dụng hiển thị **màn hình xem lại ảnh vừa chụp**, cho phép người dùng:  
   - Nhấn **"OK"** để xác nhận lưu ảnh.  
   - Nhấn **"Chụp lại"** để hủy ảnh và quay lại màn hình chụp.  
5. Nếu người dùng chọn **"OK"**, hệ thống gọi **module phân loại** để nhận diện nội dung ảnh.  
6. Dựa trên **thời gian và môn học trong lịch**, ảnh được **đặt tên và lưu vào đúng thư mục trong thư viện (gallery)**.  
7. Sau khi lưu xong, người dùng được chuyển về **màn hình chụp ảnh** để tiếp tục chụp ảnh khác.

---

## 3. Luồng Tìm kiếm & Xem lại ảnh 🗂️

**Mục tiêu:**  
Cho phép người dùng xem lại ảnh đã chụp và tìm kiếm ảnh theo từ khóa hoặc theo thư mục (môn học, ngày học, v.v.).

<p align="center">
<img width="70%" alt="Gallery" src="https://github.com/user-attachments/assets/c7e4bfda-bed3-400d-85ed-96f612940c90" />
</p>

**Luồng chi tiết:**

1. Người dùng truy cập **màn hình Thư viện (Gallery)**.
2. Có hai cách để tìm ảnh:
    - **Cách 1:** Sử dụng **thanh tìm kiếm (Search bar)** để tìm ảnh theo từ khóa.
    - **Cách 2:** Duyệt **thủ công qua các thư mục** (theo ngày, môn học, hoặc tag).
3. Nếu kết quả tìm kiếm **phù hợp**, hệ thống hiển thị danh sách ảnh tương ứng.
4. Nếu người dùng **không hài lòng với kết quả**, có thể chỉnh lại từ khóa hoặc chọn cách duyệt thủ công.
5. Khi người dùng chọn một ảnh cụ thể, hệ thống hiển thị **chi tiết ảnh**.

---