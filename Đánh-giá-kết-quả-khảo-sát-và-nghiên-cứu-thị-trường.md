# Tổng hợp kết quả khảo sát

## Thời điểm kết thúc khảo sát
- **Ngày kết thúc khảo sát:** 20/09/2025  
- **Số lượng phản hồi hợp lệ:** 103 phản hồi  
- **Mục tiêu ban đầu:** Khảo sát được thiết kế với mục tiêu thu thập 100 phản hồi, trong đó ít nhất 80% đến từ nhóm đối tượng chính là học sinh, sinh viên. Kết quả thực tế cho thấy nhóm đã đạt được mục tiêu này.

## Phân tích dữ liệu khảo sát

### Độ tuổi & nghề nghiệp của người tham gia khảo sát
- Đa số thuộc nhóm 18–22 tuổi, chủ yếu là học sinh/sinh viên.
- Khảo sát đã tiếp cận đúng đối tượng mục tiêu.  
![Cơ cấu độ tuổi và nghề nghiệp](../images/thanhphankhaosat.png)

### Thói quen chụp & lưu trữ ảnh bài giảng
- Sinh viên thường xuyên chụp ảnh bài giảng bằng điện thoại.
- Lưu trữ phổ biến: lưu trực tiếp trên điện thoại, gửi vào Zalo/Messenger, hoặc tải lên Drive.
- Việc lưu trữ chưa có hệ thống nên ảnh dễ lẫn với ảnh đời thường.
- Nhiều sinh viên không dùng ứng dụng chuyên biệt nào để quản lý ảnh bài giảng.  

![Tần suất chụp ảnh](../images/tansuat.png)  
![Các cách lưu trữ ảnh](../images/luutruanh.png)  
![Ứng dụng lưu ảnh](../images/ungdung.png)

### Khó khăn khi ảnh để lẫn với ảnh khác
- Nhiều sinh viên đánh giá mức độ khó khăn khi tìm lại ảnh ở mức 4–5/5.
- Việc tìm lại ảnh chụp bài giảng rất khó khăn, khiến sinh viên cảm thấy bất tiện.  
![Mức độ khó khăn](../images/khokhitim.png)

### Thói quen phân loại ảnh
- Sinh viên thường không phân loại ảnh bài giảng hoặc chỉ thỉnh thoảng phân loại.  
![Tỷ lệ phân loại](../images/cophanloai.png)

**Nhóm có phân loại:**  
- Tạo album/thư mục thủ công, nhưng tốn thời gian, thao tác phức tạp, khó duy trì và tìm lại.  
![Thời gian phân loại](../images/tonthoigian.png)  
![Thao tác phân loại](../images/thaotac.png)  
![Không tìm được ảnh](../images/kotimdc.png)

**Nhóm không phân loại:**  
- Cảm thấy việc phân loại tốn thời gian và không biết cách quản lý ảnh hiệu quả.  
![Lý do không phân loại](../images/lidoko.png)  
![Thời gian tìm lại ảnh](../images/tocdotimkiem.png)  
![Không tìm được ảnh](../images/kotimdcb.png)

**Điểm chung:** Sinh viên đều gặp khó khăn khi phân loại và tìm lại ảnh.

### Mức độ cần thiết của ứng dụng hỗ trợ
- Đa số đánh giá mức cần thiết 4–5/5.  
![Mức độ cần thiết](../images/canthiet.png)

- Tính năng mong muốn: tự động phân loại theo lịch học, tìm kiếm theo môn/ngày học, gợi ý môn học khi chụp ảnh.  
![Tính năng mong muốn](../images/tinhnang.png)

- Luồng ưa chuộng: “chụp ảnh → app tự động tạo thư mục & phân loại”.  
![Luồng sử dụng](../images/luong.png)

## Rút ra insight & đánh giá giả định ban đầu
- **Giả định ban đầu:** Sinh viên thường xuyên chụp bài giảng, nhưng ảnh lẫn với ảnh đời thường, tìm lại khó.  
- **Nhóm có phân loại:** Vẫn tốn thời gian, thao tác phức tạp, không nhất quán.  
- **Nhóm không phân loại:** Ảnh lẫn với ảnh cá nhân, khó tìm khi cần.  
- **Insight:** Dù phân loại hay không, sinh viên đều gặp vấn đề. Cần công cụ tự động phân loại & tìm kiếm.  
- **Kiểm chứng:** Khảo sát xác nhận giả định chính xác. Giải pháp tự động là nhu cầu bức thiết.

## Tự đánh giá quá trình khảo sát
- **Mức độ đạt mục tiêu:** Đạt yêu cầu và tỷ lệ sinh viên 80%.  
- **Khó khăn:** Chưa tiếp cận đủ nhóm sinh viên ở nhiều ngành/trường.  
- **Bài học:** Cần kênh triển khai hiệu quả hơn (Facebook nhóm, email, Zalo…).

# Nghiên cứu các giải pháp đã có

## Xác định mục tiêu nghiên cứu
Mục tiêu:
- Khảo sát 3–5 ứng dụng liên quan đến chụp, lưu trữ, phân loại ảnh.
- Đánh giá điểm mạnh, điểm yếu, khoảng trống.
- Chứng minh cần một giải pháp mới tự động phân loại ảnh theo môn/thời khóa biểu.

## Bộ tiêu chí đánh giá

### Tính năng
| Tiêu chí | Cách đo cụ thể | Thang điểm |
|---------|---------------|-----------|
| Tích hợp lịch | Đồng bộ thời khóa biểu/Google Calendar | Y/N |
| Tạo album | Khả năng tạo album theo ý muốn | Y/N |
| Tự động tạo & gán ảnh đúng album | Tỉ lệ ảnh đúng album (20 ảnh thử) | 0–100% |
| Đặt tên ảnh tự động | Đúng cấu trúc *Môn_Buổi_Thời-gian* | Y/N |
| Xử lý “ảnh lang thang” | Phát hiện/nhắc nhở trong 24h | Y/N |
| Thêm ảnh ngoài app | Import ảnh camera mặc định & phân loại | Y/N |
| Chạy offline | Chụp/lưu khi không mạng | Y/N |

### Trải nghiệm người dùng
| Tiêu chí | Cách đo (từ insight) | Thang điểm |
|---------|----------------------|-----------|
| Số thao tác chụp & lưu | Từ mở app → ảnh lưu & phân loại | Số bước |
| Thời gian thao tác | Từ mở app → ảnh phân loại xong | Giây |
| Tốc độ truy xuất | Thời gian tìm lại 1 ảnh cụ thể | Giây |
| Độ ổn định | Số lần crash trong 30 lần chụp | Số lần |

## Thực tế trải nghiệm giải pháp
Nhóm thử nghiệm 5 ứng dụng: **Microsoft Lens, Google Photos, CamScanner, Notion, Evernote**.  
Quy trình: chụp ảnh nhiều môn 2 ngày, import ảnh ngoài, đo khả năng phân loại, đặt tên, tốc độ, offline.  
Ngoài ra tham khảo review App Store/CH Play.

### Microsoft Lens
- Chụp bảng rõ nét, nhanh nhưng **không phân loại tự động**, phải đặt tên thủ công.
![Lens screenshot](../images/test/len1.jpg)

### Google Photos
- Phân loại theo thời gian/địa điểm, không tự động tạo album theo lịch học.
![Google Photos](../images/test/photo1.jpg)

### CamScanner
- Scan, chỉnh ảnh tốt, sắp xếp folder thủ công, nhiều quảng cáo.
![CamScanner](../images/test/Cam1.jpg)

### Notion
- Tạo page cho từng môn, import ảnh ngoài, đặt tên linh hoạt, nhưng chậm và thủ công.
![Notion](../images/test/notion1.jpg)

### Evernote
- Ghi chú kèm ảnh, tìm kiếm tốt, liên kết Google Calendar, nhưng không tự gắn ảnh vào lịch.
![Evernote](../images/test/evernote1.jpg)

## Báo cáo nghiên cứu thị trường

| Tiêu chí | MS Lens | Google Photos | CamScanner | Notion | Evernote |
|---------|--------|--------------|-----------|-------|---------|
| **Tích hợp lịch** | N | N | N | N | Y |
| **Tạo album** | Y | Y | Y | Y | Y |
| **Tự động gán ảnh vào album** | N | N | N | N | N |
| **Đặt tên ảnh tự động** | N | N | N | N | N |
| **Xử lý “ảnh lang thang”** | N | N | N | N | N |
| **Thêm ảnh ngoài app** | Y | Y | Y | Y | Y |
| **Chạy offline** | Y | Y | Y | Y | Y |
| **Số thao tác chụp & lưu** | ~9 | ~10 | ~9 | ~11 | ~10 |
| **Thời gian thao tác (giây)** | ~50 | ~45 | ~65 | ~55 | ~45 |
| **Tốc độ truy xuất (giây)** | ~7 | ~6 | ~8 | ~7 | ~8 |
| **Độ ổn định (crash)** | 0 | 0 | 0 | 0 | 0 |

### Nhận xét & Kết luận
- Hầu hết ứng dụng **không hỗ trợ đồng bộ thời khóa biểu** và **không tự động tạo album/buổi học**.
- Không ứng dụng nào đặt tên ảnh tự động theo cấu trúc *Môn_Buổi_Thời gian*.

**Kết luận:**  
Các giải pháp hiện tại chỉ giải quyết một phần nhu cầu (chụp nhanh, tìm kiếm từ khóa)  
nhưng **không đáp ứng insight khảo sát**: giảm gánh nặng phân loại thủ công và tìm ảnh bài giảng theo lịch.  
Điều này chứng minh tính cần thiết của đề tài nhóm: **ứng dụng chuyên biệt tự động chụp & phân loại ảnh bài giảng theo thời khóa biểu**.
