# 📱 User Flows - Ứng dụng Quản lý Ghi chú & Lịch học

Đây là tổng hợp 5 luồng người dùng chính trong ứng dụng, được thiết kế để tối ưu hóa quy trình học tập và ghi chú.

## Mục lục
1. [Đăng nhập 🌐](#1-đăng-nhập-)
2. [Chụp ảnh & Phân loại 📸](#2-luồng-chụp-ảnh--phân-loại-)
3. [Tìm kiếm & Xem lại ảnh 🗂️](#3-luồng-tìm-kiếm--xem-lại-ảnh-️)
4. [Thêm Lịch 📅](#4-luồng-thêm-lịch-)
5. [Chỉnh sửa Chi tiết Ảnh 📝](#5-luồng-chỉnh-sửa-chi-tiết-ảnh-metadata-)

---

## 1. Đăng nhập 🌐

**Mục tiêu:** Cho phép người dùng đăng nhập bằng tài khoản Google để đồng bộ dữ liệu và cấp quyền truy cập Google Calendar.

**Luồng chi tiết:**

1. Nếu chưa thực hiện đăng nhập, người dùng được chuyển đến **màn hình đăng nhập**.
2. Người dùng ấn vào nút **"Đăng nhập"**.
3. Hệ thống chuyển hướng đến trang **Google OAuth**.
4. Người dùng đăng nhập tài khoản Google của mình.
5. Google hiển thị hộp thoại **xin cấp quyền truy cập Calendar**.
6. Người dùng chọn **"Đồng ý" (Grant access)** hoặc **"Từ chối"**.
    * **Đồng ý**: Hệ thống nhận token truy cập và lưu thông tin đăng nhập.
    * **Từ chối**: Hệ thống thông báo lỗi và quay lại màn hình đăng nhập.
7. Sau khi đăng nhập thành công, người dùng được chuyển đến **màn hình chính**.

**Sơ đồ userflow:**
```mermaid
flowchart LR
    %% ========== LUỒNG ĐĂNG NHẬP ==========
    Start([Bắt đầu ứng dụng]) --> A[Màn hình Đăng nhập]
    
    A --> B{Nhấn<br/>Đăng nhập Google}
    B --> C[Chuyển hướng<br/>Google OAuth]
    C --> D{Đăng nhập<br/>thành công?}
    
    D -- Không --> A
    D -- Có --> E[Hộp thoại<br/>xin quyền Calendar]
    
    E --> F{Người dùng<br/>cấp quyền?}
    F -- Từ chối --> G[Hiển thị<br/>thông báo lỗi]
    G --> A
    
    F -- Đồng ý --> H[Lưu token<br/>& thông tin]
    H --> Success([Đăng nhập thành công<br/>→ Màn hình chính])

    %% ========== STYLING PASTEL ==========
    classDef start fill:#C8E6C9,stroke:#81C784,stroke-width:2px,color:#2E7D32
    classDef process fill:#BBDEFB,stroke:#64B5F6,stroke-width:2px,color:#1565C0
    classDef decision fill:#FFE0B2,stroke:#FFB74D,stroke-width:2px,color:#EF6C00
    classDef error fill:#FFCDD2,stroke:#E57373,stroke-width:2px,color:#D32F2F
    classDef success fill:#DCEDC8,stroke:#AED581,stroke-width:2px,color:#558B2F
    
    class Start,Success success
    class A,C,E,H process
    class B,D,F decision
    class G error
```

---

## 2. Luồng Chụp ảnh & Phân loại 📸

**Mục tiêu:** Cho phép người dùng chụp ảnh, hệ thống phân loại ảnh theo lịch học (từ Google Calendar) và lưu lại kết quả.

**Luồng chi tiết:**

1. Người dùng truy cập **màn hình chụp ảnh**.
2. Nhấn nút **"Chụp ảnh"**.
3. Ảnh được **lưu tạm thời** trong hệ thống.
4. Ứng dụng hiển thị **màn hình xem lại ảnh vừa chụp**, cho phép người dùng:
    * Nhấn **"OK"** để xác nhận lưu ảnh.
    * Nhấn **"Chụp lại"** để hủy ảnh và quay lại màn hình chụp.
5. Nếu người dùng chọn **"OK"**, hệ thống gọi **module phân loại** để phân loại ảnh.
6. Dựa trên **thời gian và môn học trong lịch**, ảnh được **đặt tên và lưu vào đúng thư mục trong thư viện (gallery)**.
7. Sau khi lưu xong, người dùng được chuyển về **màn hình chụp ảnh** để tiếp tục chụp ảnh khác.

**Sơ đồ userflow:**
```mermaid
flowchart LR
    %% ========== LUỒNG CHỤP ẢNH ==========
    Start([Màn hình chính]) --> A[Màn hình<br/>chụp ảnh]
    
    A --> B{Nhấn nút<br/>Chụp ảnh}
    B --> C[Lưu ảnh<br/>tạm thời]
    C --> D[Màn hình<br/>xem lại ảnh]
    
    D --> E{Lựa chọn<br/>người dùng?}
    E -- Chụp lại --> A
    E -- OK --> F[Gọi module<br/>phân loại]
    
    F --> G[Phân tích<br/>thời gian & lịch]
    G --> H[Đặt tên<br/>& phân loại]
    H --> I[Lưu vào<br/>thư mục Gallery]
    I --> Success([Hoàn tất<br/>→ Quay lại chụp ảnh])

    %% ========== STYLING PASTEL ==========
    classDef start fill:#F3E5F5,stroke:#BA68C8,stroke-width:2px,color:#7B1FA2
    classDef process fill:#E1F5FE,stroke:#4FC3F7,stroke-width:2px,color:#0277BD
    classDef decision fill:#F0F4C3,stroke:#DCE775,stroke-width:2px,color:#AFB42B
    classDef success fill:#E8F5E8,stroke:#A5D6A7,stroke-width:2px,color:#388E3C
    classDef ai fill:#E8EAF6,stroke:#7986CB,stroke-width:2px,color:#3949AB
    
    class Start,Success success
    class A,C,D,G,H,I process
    class B,E decision
    class F ai
```

---

## 3. Luồng Tìm kiếm & Xem lại ảnh 🗂️

**Mục tiêu:** Cho phép người dùng xem lại ảnh đã chụp và tìm kiếm ảnh theo từ khóa hoặc theo thư mục (môn học, ngày học, v.v.).

**Luồng chi tiết:**

1. Người dùng truy cập **màn hình Thư viện (Gallery)**.
2. Có hai cách để tìm ảnh:
    * **Cách 1:** Sử dụng **thanh tìm kiếm (Search bar)** để tìm ảnh theo từ khóa.
    * **Cách 2:** Duyệt **thủ công qua các thư mục** (theo ngày, môn học, hoặc tag).
3. Nếu kết quả tìm kiếm **phù hợp**, hệ thống hiển thị danh sách ảnh tương ứng.
4. Nếu người dùng **không hài lòng với kết quả**, có thể chỉnh lại từ khóa hoặc chọn cách duyệt thủ công.
5. Khi người dùng chọn một ảnh cụ thể, hệ thống hiển thị **chi tiết ảnh**.

**Sơ đồ userflow:**
```mermaid
flowchart LR
    %% ========== LUỒNG TÌM KIẾM ==========
    Start([Màn hình Gallery]) --> A{Phương thức<br/>tìm kiếm?}
    
    A -- Tìm kiếm<br/>theo từ khóa --> B[ Nhập từ khóa<br/>vào Search bar]
    A -- Duyệt thủ công<br/>theo thư mục --> C[Chọn thư mục:<br/>• Ngày<br/>• Môn học<br/>]
    
    B --> D[Hệ thống<br/>tìm kiếm]
    C --> D
    
    D --> E{Kết quả<br/>phù hợp?}
    E -- Không --> F[Chỉnh sửa<br/>từ khóa]
    F --> A
    
    E -- Có --> G[Hiển thị<br/>danh sách ảnh]
    G --> H[Chọn ảnh<br/>cụ thể]
    H --> Success([Màn hình<br/>Chi tiết ảnh])

    %% ========== STYLING PASTEL ==========
    classDef start fill:#E0F2F1,stroke:#80CBC4,stroke-width:2px,color:#00695C
    classDef process fill:#FCE4EC,stroke:#F06292,stroke-width:2px,color:#AD1457
    classDef decision fill:#FFF3E0,stroke:#FFCC80,stroke-width:2px,color:#EF6C00
    classDef success fill:#E8F5E8,stroke:#A5D6A7,stroke-width:2px,color:#388E3C
    classDef option fill:#EDE7F6,stroke:#B39DDB,stroke-width:2px,color:#4527A0
    
    class Start,Success success
    class B,C,G,H process
    class A,D,E decision
    class F option
```
---

## 4. Luồng Thêm Lịch 📅

**Mục tiêu:** Cho phép người dùng thủ công thêm các sự kiện, lịch học, hoặc ghi chú vào hệ thống và đồng bộ với Google Calendar.

**Luồng chi tiết:**

1. Người dùng truy cập **màn hình Lịch (Schedule)**.
2. Nhấn vào nút **"Thêm Lịch" (+)**.
3. Ứng dụng hiển thị **màn hình Thêm Lịch (Add View Schedule)** với các trường nhập liệu.
4. Người dùng nhập các thông tin cần thiết:
    * **Tên sự kiện/Môn học**
    * **Thời gian bắt đầu/kết thúc**
    * **Lặp lại** (Repeat)
    * **Địa điểm** (Optional)
    * **Mô tả/Ghi chú** (Optional)
5. Người dùng nhấn nút **"Lưu" (Save)**.
6. **Hệ thống xử lý:**
    * Hệ thống lưu sự kiện vào cơ sở dữ liệu nội bộ.
    * Nếu đã cấp quyền Google Calendar: Sự kiện được **đồng bộ tự động** lên Google Calendar.
7. Sau khi lưu thành công, người dùng được chuyển về **màn hình Lịch (Schedule)**, và sự kiện mới được hiển thị.

**Sơ đồ userflow:**
```mermaid
flowchart LR
    %% ========== LUỒNG THÊM LỊCH ==========
    Start([Màn hình Lịch]) --> A{Nhấn nút<br/>+ Thêm Lịch}
    
    A --> B[Màn hình form<br/>nhập thông tin]
    B --> C[Nhập đầy đủ:<br/>• Tên sự kiện<br/>• Thời gian<br/>• Lặp lại<br/>• Địa điểm<br/>• Mô tả]
    
    C --> D{Nhấn<br/>Lưu}
    D --> E[Lưu vào<br/>database nội bộ]
    
    E --> F{Đã cấp quyền<br/>Google Calendar?}
    F -- Không --> G[Thông báo<br/>thành công]
    F -- Có --> H[Đồng bộ với<br/>Google Calendar]
    H --> G
    
    G --> Success([Quay lại<br/>Màn hình Lịch])

    %% ========== STYLING PASTEL ==========
    classDef start fill:#FFF8E1,stroke:#FFD54F,stroke-width:2px,color:#FF8F00
    classDef process fill:#E0F7FA,stroke:#4DD0E1,stroke-width:2px,color:#00838F
    classDef decision fill:#F3E5F5,stroke:#BA68C8,stroke-width:2px,color:#7B1FA2
    classDef success fill:#E8F5E8,stroke:#A5D6A7,stroke-width:2px,color:#388E3C
    classDef sync fill:#E8EAF6,stroke:#7986CB,stroke-width:2px,color:#3949AB
    
    class Start,Success success
    class B,C,E,G process
    class A,D,F decision
    class H sync
```

---

## 5. Luồng Chỉnh sửa Chi tiết Ảnh 📝

**Mục tiêu:** Cho phép người dùng chỉnh sửa tên, thư mục (folder), tag (thẻ), và ghi chú (note) cho một ảnh đã chụp.

**Luồng chi tiết:**

1. Người dùng truy cập **màn hình Thư viện (Gallery)** và chọn một ảnh để xem **Chi tiết Ảnh (Details)**.
2. Trên màn hình Chi tiết Ảnh, người dùng nhấn vào nút **"Chỉnh sửa" (Edit)**.
3. Ứng dụng hiển thị **màn hình Chỉnh sửa**, cho phép người dùng thay đổi:
    * **Tên ảnh**
    * **Thư mục** (Có thể chọn thư mục hiện có hoặc **Tạo thư mục mới**).
    * **Ghi chú** (Note).
4. Người dùng thực hiện các thay đổi cần thiết.
    * *Lưu ý:* Nếu chọn **"Tạo thư mục mới"**, người dùng nhập tên thư mục và nhấn **"Xong"**.
5. Hệ thống cập nhật thông tin cho ảnh trong cơ sở dữ liệu.
6. Người dùng được chuyển về **màn hình Chi tiết Ảnh**, với các thông tin đã được cập nhật.

**Sơ đồ userflow:**
```mermaid
flowchart LR
    %% ========== LUỒNG CHỈNH SỬA ==========
    Start([Gallery → Chọn ảnh]) --> A[Màn hình<br/>Chi tiết ảnh]
    
    A --> B{Nhấn nút<br/>Chỉnh sửa}
    B --> C[Màn hình chỉnh sửa<br/>metadata]
    
    C --> D{Thao tác<br/>chỉnh sửa?}
    D -- Sửa tên ảnh --> E[Cập nhật<br/>tên mới]
    D -- Thay đổi thư mục --> F{Loại thư mục?}
    D -- Thêm ghi chú --> G[Thêm/chỉnh sửa<br/>ghi chú]
    
    F -- Chọn có sẵn --> H[Chọn từ<br/>danh sách]
    F -- Tạo mới --> I[Nhập tên<br/>thư mục mới]
    
    E --> J{Lưu thay đổi?}
    G --> J
    H --> J
    I --> J
    
    J -- Có --> K[Cập nhật<br/>database]
    J -- Không --> A
    
    K --> Success([Quay lại<br/>Chi tiết ảnh<br/>với thông tin mới])

    %% ========== STYLING PASTEL ==========
    classDef start fill:#F3E5F5,stroke:#BA68C8,stroke-width:2px,color:#7B1FA2
    classDef process fill:#E1F5FE,stroke:#4FC3F7,stroke-width:2px,color:#0277BD
    classDef decision fill:#FFF3E0,stroke:#FFCC80,stroke-width:2px,color:#EF6C00
    classDef success fill:#E8F5E8,stroke:#A5D6A7,stroke-width:2px,color:#388E3C
    classDef edit fill:#FCE4EC,stroke:#F06292,stroke-width:2px,color:#AD1457
    
    class Start,Success success
    class A,C,E,G,H,I,K process
    class B,D,F,J decision
```