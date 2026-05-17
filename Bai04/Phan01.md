# Phần 1 - Phân tích logic

## Bối cảnh

Công ty tài chính đang vận hành song song hai hệ thống có yêu cầu khác nhau:

- **Legacy core banking**: ưu tiên độ tin cậy cực cao, bảo mật chặt chẽ, hỗ trợ giao dịch phân tán và tuân thủ chuẩn tài chính.
- **Microservices mới**: ưu tiên tốc độ phát triển, khả năng mở rộng, hiệu suất cao và linh hoạt cho web/mobile.

Mục tiêu của phần này là chọn giao thức Web Service phù hợp cho từng mảng hệ thống.

## Kết luận đề xuất

- **Legacy core banking**: nên dùng **SOAP**
- **Microservices mới**: nên dùng **REST**

Đây là phương án phù hợp nhất với đặc tính nghiệp vụ và kỹ thuật của từng hệ thống.

## 1.1 So sánh theo tiêu chí

### Hiệu suất

- **SOAP**: nặng hơn do XML và lớp chuẩn hóa phức tạp.
- **REST**: nhẹ hơn, nhanh hơn, tiết kiệm tài nguyên hơn.

**Kết luận**: REST tốt hơn cho microservices; SOAP chấp nhận được cho legacy vì ưu tiên tính chuẩn hóa.

### Bảo mật

- **SOAP**: mạnh ở message-level security với WS-Security.
- **REST**: thường dùng HTTPS/TLS, OAuth2, JWT.

**Kết luận**: SOAP phù hợp hơn cho core banking; REST đủ tốt cho microservices nếu triển khai chuẩn.

### Độ phức tạp

- **SOAP**: phức tạp hơn, cần WSDL, XSD và tooling enterprise.
- **REST**: đơn giản hơn, dễ bảo trì hơn.

**Kết luận**: REST phù hợp hơn với nhịp phát triển nhanh.

### Khả năng phát triển

- **SOAP**: quy trình nặng, thay đổi chậm hơn.
- **REST**: linh hoạt, phù hợp agile và release liên tục.

**Kết luận**: REST là lựa chọn đúng cho hệ thống số mới.

### Khả năng tích hợp

- **SOAP**: mạnh với hệ thống doanh nghiệp cũ và middleware truyền thống.
- **REST**: mạnh với web/mobile và các dịch vụ hiện đại.

**Kết luận**: SOAP cho legacy integration, REST cho digital channels.

## 1.2 Phân tích lựa chọn

### SOAP cho Legacy core banking

#### Lý do phù hợp

- **Tính toàn vẹn dữ liệu cao**
  - Hệ thống ngân hàng lõi cần kiểm soát nghiêm ngặt các giao dịch.
  - SOAP phù hợp hơn trong môi trường cần hợp đồng dịch vụ rõ ràng và chặt chẽ.

- **Bảo mật mạnh**
  - SOAP hỗ trợ **WS-Security**, cho phép:
    - ký số
    - mã hóa message
    - bảo vệ dữ liệu ở mức thông điệp
  - Điều này phù hợp với dữ liệu tài chính nhạy cảm.

- **Hỗ trợ môi trường enterprise truyền thống**
  - Legacy thường tích hợp với WSDL, XML Schema, ESB và các hệ thống doanh nghiệp cũ.
  - SOAP tương thích tốt với mô hình đó.

- **Phù hợp với distributed transactions**
  - Khi cần tính nhất quán cao giữa nhiều hệ thống, SOAP thường phù hợp hơn REST trong bối cảnh enterprise nặng quy chuẩn.

#### Hạn chế

- Payload XML nặng hơn JSON.
- Triển khai và bảo trì phức tạp hơn.
- Tốc độ phát triển chậm hơn REST.

### REST cho Microservices mới

#### Lý do phù hợp

- **Hiệu suất tốt**
  - REST thường dùng **JSON**, nhẹ hơn XML.
  - Phù hợp với mobile/web, nơi cần phản hồi nhanh và tiết kiệm tài nguyên.

- **Dễ mở rộng**
  - REST stateless, thuận lợi cho scale ngang.
  - Phù hợp với kiến trúc microservices và hạ tầng cloud.

- **Phát triển nhanh**
  - API REST đơn giản hơn, dễ test, dễ debug, dễ tích hợp với CI/CD.
  - Thích hợp với việc triển khai tính năng mới liên tục.

- **Tích hợp tốt với hệ sinh thái hiện đại**
  - Dễ dùng với API Gateway, load balancing, caching và các ứng dụng frontend hiện đại.

#### Hạn chế

- Không có cơ chế message security chuẩn kiểu WS-Security như SOAP.
- Distributed transaction không phải điểm mạnh mặc định.
- Nếu thiết kế kém, dễ phát sinh nhiều phiên bản API và khó quản lý.

