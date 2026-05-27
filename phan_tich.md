Phần 1: Phân tích logic và thách thức kiểm thử

 1. Các thách thức kiểm thử khi hệ thống có nhiều service giao tiếp
Trong hệ thống gồm nhiều thành phần độc lập (UserService, BookingService, NotificationService) giao tiếp qua REST API, 
việc kiểm thử gặp những thách thức lớn sau:
- Sự phụ thuộc dữ liệu (Data Dependency): BookingService không thể hoạt động độc lập nếu không có thông tin xác thực từ UserService. 
Luồng dữ liệu bị phân tán, khó đồng bộ trạng thái.
- Điểm gãy giao tiếp (Integration Failures): Từng service chạy riêng lẻ có thể đúng, nhưng hệ thống sẽ gãy nếu có sự thay đổi về cấu trúc 
JSON payload, sai lệch URL endpoint, hoặc sai mã lỗi HTTP giữa các service.
- Xử lý bất đồng bộ và độ trễ: Gửi email/SMS qua NotificationService có thể gặp trễ mạng hoặc lỗi kết nối từ bên thứ ba, rất khó giả lập 
trong môi trường kiểm thử thông thường.

 2. Tại sao chỉ sử dụng Unit Test là chưa đủ?
Unit Test chỉ kiểm thử một khối mã hoặc một class cô lập (bằng cách mock tất cả dependency).
- Unit Test đảm bảo logic tính toán của hàm chạy đúng, nhưng bị mù trước các lỗi cấu hình mạng, cấu hình kết nối Database, và tính 
đúng đắn của các câu lệnh SQL thực tế.
- Nếu chỉ có Unit Test, hệ thống vẫn có thể sập khi chạy thật do sai cấu hình Spring Context hoặc sai giao thức truyền tải.

 3. Vai trò của các loại kiểm thử khác
- Integration Test (Kiểm thử tích hợp): Đảm bảo sự tương tác chính xác giữa code của ta với các thành phần thực tế như Cơ sở dữ liệu 
(Database) hoặc các Service nội bộ khác.
- API Test (Kiểm thử giao diện lập trình): Kiểm tra tính đúng đắn của giao thức HTTP (Request/Response, Header, HTTP Status Code, Validation đầu vào).
- End-to-End Test (Kiểm thử toàn trình - E2E): Mô phỏng luồng đi thực tế của người dùng từ lúc bấm nút đặt lịch 
(tạo user -> đặt lịch -> nhận email), đảm bảo toàn bộ hệ thống phối hợp nhịp nhàng.

Phần 2: Thiết kế chiến lược kiểm thử cho hệ thống

 1. Mô hình Kim tự tháp kiểm thử (Test Pyramid)
Để tối ưu chi phí và thời gian, hệ thống sẽ áp dụng mô hình Kim tự tháp tiêu chuẩn với tỷ lệ phân bổ như sau:



- Tầng đáy - Unit Test (Chiếm khoảng 70%): Số lượng lớn nhất, chạy nhanh nhất, chi phí rẻ nhất. Tập trung test kỹ logic xử lý của tầng Service.
- Tầng giữa - Integration Test & API Test (Chiếm khoảng 20%): Số lượng vừa phải. Kiểm tra việc lưu trữ DB và các endpoint Controller.
- Tầng đỉnh - End-to-End Test (Chiếm khoảng 10%): Số lượng ít nhất, chạy chậm và tốn chi phí nhất. Chỉ tập trung vào các luồng 
nghiệp vụ cốt lõi của khách hàng.

 2. Đề xuất bộ công cụ kiểm thử (Tech Stack)
- JUnit 5: Framework nền tảng để quản lý và thực thi tất cả các ca kiểm thử.
- Mockito: Dùng trong Unit Test để giả lập (mock) hành vi của các service phụ thuộc hoặc tầng Repository.
- AssertJ: Thư viện viết các câu lệnh khẳng định (assertions) dạng mượt mà (fluent), giúp code test dễ đọc, dễ bảo trì.
- Spring Boot Test & @DataJpaTest: Dùng cho Integration Test tầng lưu trữ, chạy trực tiếp trên Database trong RAM (như H2 Database) 
để kiểm tra câu lệnh SQL thực tế.
- @WebMvcTest: Dùng cho API Test để kiểm thử lát cắt tầng Controller (HTTP Status 200, 400, 500 và Validation dữ liệu đầu vào) 
mà không cần khởi động toàn bộ ứng dụng.
- REST Assured: Công cụ mạnh mẽ để viết các ca kiểm thử API tự động, mô phỏng việc gửi request HTTP thật và kiểm tra dữ liệu JSON trả về.

 3. Quản lý Coverage bằng JaCoCo
- Thiết lập ngưỡng tối thiểu: Cấu hình JaCoCo Quality Gate trong file build tự động (ví dụ: `build.gradle`) bắt buộc hệ thống phải 
đạt tối thiểu 80% Line Coverage và 70% Branch Coverage.
- Lý do cần thiết lập ngưỡng: Tạo ra một "hàng rào chất lượng" tự động. Nếu lập trình viên viết code mới hoặc sửa code cũ mà quên viết test 
(khiến coverage tụt xuống dưới ngưỡng), quá trình build sẽ lập tức bị hủy bỏ (failed). Điều này ép buộc toàn đội phải duy trì kỷ luật viết test.

 4. Cách kiểm thử giao tiếp giữa các service thông qua API
Để kiểm thử việc giao tiếp giữa UserService, BookingService, và NotificationService mà không cần bật cả 3 service lên cùng lúc,áp dụng 2 kỹ thuật:
- Mocking REST Client (Tầng thấp): Sử dụng `MockRestServiceServer` đi kèm của Spring để giả lập phản hồi (Response) từ một API bên ngoài 
khi BookingService gọi sang.
- API Contract Testing (Tầng cao): Định nghĩa sẵn một "hợp đồng" cấu trúc JSON giữa các service. Bộ test của service này sẽ chạy dựa trên 
file hợp đồng đó để đảm bảo chỉ cần một bên thay đổi cấu trúc API, hệ thống test sẽ cảnh báo ngay lập tức.

 5. Tự động hóa quy trình kiểm thử (Automation Build)
Để giảm tối đa việc kiểm thử thủ công và phát hiện lỗi sớm:
- Tích hợp vào lệnh Build: Cấu hình để mỗi khi lập trình viên chạy lệnh biên dịch dự án (ví dụ: `gradlew build` hoặc `mvn clean package`), 
toàn bộ bộ test (Unit + Integration) bắt buộc phải tự động kích hoạt.
- Chặn mã nguồn lỗi: Nếu có bất kỳ test case nào bị gãy (Failed) hoặc không đạt ngưỡng JaCoCo coverage, quá trình build sẽ dừng lại 
ngay lập tức và không tạo ra file chạy (`.jar`).
- Lợi ích: Đảm bảo mã nguồn của tất cả lập trình viên khi phát triển song song luôn giữ được tính nhất quán, không ai có thể vô tình 
đưa code lỗi vào nhánh chung của dự án.