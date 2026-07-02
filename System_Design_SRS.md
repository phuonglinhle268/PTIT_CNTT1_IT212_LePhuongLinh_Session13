# TÀI LIỆU ĐẶC TẢ HỆ THỐNG (SRS)
## Hệ thống Quản lý Bệnh viện Đa khoa — SmartHospital

**Phiên bản:** 1.0
**Vai trò biên soạn:** IT Consultant & System Analyst

---

## 1. Giới thiệu

### 1.1 Mục đích
Tài liệu này đặc tả yêu cầu chức năng và phi chức năng cho hệ thống **SmartHospital** — nền tảng quản lý bệnh viện 
đa khoa nhằm số hóa toàn bộ quy trình từ đặt lịch khám, tiếp nhận, khám chữa bệnh, 
quản lý hồ sơ bệnh án, nội trú, đến thanh toán viện phí.

### 1.2 Vấn đề cần giải quyết (Problem Statement)
Các bệnh viện truyền thống thường gặp các vấn đề: bệnh nhân phải xếp hàng chờ đợi lâu để đăng ký khám; 
hồ sơ bệnh án lưu trữ rời rạc trên giấy khiến bác sĩ khó tra cứu lịch sử điều trị; 
việc quản lý giường bệnh nội trú thủ công dễ dẫn đến sai sót, quá tải; quy trình thanh toán viện phí 
và bảo hiểm y tế tốn nhiều thời gian đối chiếu. 
SmartHospital được xây dựng để giải quyết các vấn đề trên bằng cách số hóa và tự động hóa quy trình vận hành bệnh viện.

### 1.3 Mục tiêu dự án
- Giảm thời gian chờ đăng ký khám của bệnh nhân.
- Tập trung hóa hồ sơ bệnh án điện tử (EMR), hỗ trợ tra cứu nhanh cho bác sĩ.
- Tối ưu hóa việc phân bổ giường bệnh nội trú theo thời gian thực.
- Tự động hóa tính toán viện phí, đối chiếu bảo hiểm y tế.
- Cung cấp báo cáo, thống kê phục vụ ra quyết định quản lý.

### 1.4 Phạm vi hệ thống (Scope)
Hệ thống bao gồm 5 phân hệ (module) cốt lõi:
1. Đặt lịch & Tiếp nhận (Appointment & Registration)
2. Hồ sơ bệnh án điện tử (EMR)
3. Khám & Kê đơn (Consultation & Prescription)
4. Viện phí & Bảo hiểm (Billing & Insurance)
5. Quản lý Nội trú & Giường bệnh (Inpatient & Bed Management)

Hệ thống **không bao gồm**: quản lý dây chuyền xét nghiệm chuyên sâu (LIS), 
quản lý chuỗi cung ứng dược phẩm với nhà cung cấp bên ngoài — các phần này được xem là tích hợp trong giai đoạn sau.

---

## 2. Đối tượng người dùng (Actors)

| # | Actor | Mô tả vai trò |
|---|-------|----------------|
| 1 | **Bệnh nhân (Patient)** | Đặt lịch khám, xem hồ sơ bệnh án cá nhân, xem hóa đơn và thanh toán trực tuyến |
| 2 | **Bác sĩ (Doctor)** | Khám bệnh, chẩn đoán, kê đơn thuốc, cập nhật hồ sơ bệnh án |
| 3 | **Y tá/Điều dưỡng (Nurse)** | Theo dõi bệnh nhân nội trú, thực hiện y lệnh, cập nhật tình trạng giường bệnh |
| 4 | **Lễ tân/Thu ngân (Receptionist/Cashier)** | Tiếp nhận bệnh nhân, xếp lịch khám, lập hóa đơn, thu viện phí |
| 5 | **Quản lý bệnh viện (Hospital Manager)** | Quản lý nhân sự, xem báo cáo doanh thu, cấu hình hệ thống |

---

## 3. User Stories

### 3.1 Bệnh nhân
- Là bệnh nhân, tôi muốn đặt lịch khám trực tuyến, để không phải xếp hàng chờ tại quầy.
- Là bệnh nhân, tôi muốn xem lại lịch sử khám bệnh và đơn thuốc của mình, để theo dõi tình trạng sức khỏe.
- Là bệnh nhân, tôi muốn xem và thanh toán hóa đơn viện phí trực tuyến, để tiết kiệm thời gian đi lại.

### 3.2 Bác sĩ
- Là bác sĩ, tôi muốn xem lịch hẹn khám trong ngày, để sắp xếp thời gian khám hợp lý.
- Là bác sĩ, tôi muốn truy cập nhanh hồ sơ bệnh án của bệnh nhân, để đưa ra chẩn đoán chính xác.
- Là bác sĩ, tôi muốn kê đơn thuốc điện tử, để giảm sai sót khi kê tay.

### 3.3 Y tá
- Là y tá, tôi muốn xem danh sách bệnh nhân nội trú theo ca trực, để theo dõi và chăm sóc kịp thời.
- Là y tá, tôi muốn cập nhật tình trạng giường bệnh (trống/đang sử dụng), để hỗ trợ phân bổ giường hiệu quả.
- Là y tá, tôi muốn ghi nhận việc thực hiện y lệnh của bác sĩ, để đảm bảo tuân thủ phác đồ điều trị.

### 3.4 Lễ tân/Thu ngân
- Là lễ tân, tôi muốn tiếp nhận và xác nhận lịch hẹn của bệnh nhân, để đảm bảo quy trình khám diễn ra suôn sẻ.
- Là thu ngân, tôi muốn lập hóa đơn tự động dựa trên dịch vụ đã sử dụng, để giảm sai sót tính toán thủ công.
- Là thu ngân, tôi muốn đối chiếu thông tin bảo hiểm y tế của bệnh nhân, để tính đúng phần chi trả.

### 3.5 Quản lý bệnh viện
- Là quản lý, tôi muốn xem báo cáo doanh thu theo ngày/tháng, để đánh giá hiệu quả vận hành.
- Là quản lý, tôi muốn xem thống kê công suất sử dụng giường bệnh, để lập kế hoạch mở rộng.
- Là quản lý, tôi muốn quản lý danh sách nhân sự (bác sĩ, y tá), để phân ca làm việc hợp lý.

---

## 4. Sơ đồ Use Case

![Sơ đồ Use Case hệ thống SmartHospital](usecase.png)

*Hình 1: Sơ đồ Use Case tổng quát thể hiện tương tác của 5 actor với các chức năng chính của hệ thống, 
bao gồm chức năng "Xem báo cáo doanh thu" dành cho Quản lý bệnh viện.*

---

## 5. Sơ đồ ERD (Entity Relationship Diagram)

![Sơ đồ ERD cơ sở dữ liệu SmartHospital](erd.png)

*Hình 2: Sơ đồ ERD thể hiện các bảng dữ liệu chính và quan hệ giữa chúng.*

### 5.1 Mô tả các bảng chính

| Bảng | Mô tả | Quan hệ |
|------|-------|---------|
| PATIENT | Thông tin bệnh nhân | 1-N với APPOINTMENT, MEDICAL_RECORD, INVOICE |
| DOCTOR | Thông tin bác sĩ | 1-N với APPOINTMENT, MEDICAL_RECORD |
| APPOINTMENT | Lịch hẹn khám | N-1 với PATIENT, N-1 với DOCTOR |
| MEDICAL_RECORD | Hồ sơ bệnh án | N-1 với PATIENT, N-1 với DOCTOR; 1-N với PRESCRIPTION |
| PRESCRIPTION | Đơn thuốc | N-1 với MEDICAL_RECORD |
| BED | Giường bệnh | 1-N với ADMISSION |
| ADMISSION | Bản ghi nhập viện (bảng trung gian N-N giữa PATIENT và BED) | N-1 với PATIENT, N-1 với BED |
| INVOICE | Hóa đơn viện phí | N-1 với PATIENT; 1-N với INVOICE_ITEM |
| INVOICE_ITEM | Chi tiết dịch vụ trong hóa đơn | N-1 với INVOICE |
| NURSE | Thông tin y tá | N-N với ADMISSION (chăm sóc bệnh nhân nội trú) |

**Ghi chú:** Trường `payment_status` (Pending/Paid/Overdue) trong bảng INVOICE được bổ sung theo yêu cầu chỉnh sửa để hỗ trợ theo dõi trạng thái thanh toán.

---

## 6. Yêu cầu phi chức năng (Non-Functional Requirements)

| Loại | Yêu cầu |
|------|---------|
| Hiệu năng | Hệ thống phải xử lý được tối thiểu 500 lượt đặt lịch đồng thời |
| Bảo mật | Dữ liệu bệnh án phải được mã hóa, tuân thủ quy định bảo mật thông tin y tế |
| Khả dụng | Uptime tối thiểu 99.5%, đặc biệt trong giờ hành chính |
| Khả năng mở rộng | Kiến trúc phải hỗ trợ bổ sung thêm chi nhánh/phòng khám trong tương lai |
| Khả năng truy cập | Giao diện responsive, hỗ trợ cả desktop và thiết bị di động |

---

## 7. Kết luận

Tài liệu SRS này cung cấp nền tảng đặc tả đầy đủ cho việc phát triển hệ thống SmartHospital, bao gồm phạm vi nghiệp vụ, 
actor, user stories, sơ đồ Use Case và ERD. 
Tài liệu có thể được mở rộng thêm ở các giai đoạn tiếp theo của dự án (đặc tả API, 
wireframe giao diện, kế hoạch triển khai).