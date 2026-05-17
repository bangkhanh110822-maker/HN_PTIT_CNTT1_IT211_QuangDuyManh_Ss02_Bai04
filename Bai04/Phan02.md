# Phần 2 - Thực thi

## 2.1 Báo cáo phân tích

### Khuyến nghị kiến trúc

#### Đối với Legacy core banking

Khuyến nghị:

- Dùng **SOAP**
- Dùng **WSDL** để mô tả hợp đồng dịch vụ
- Dùng **XML Schema** để kiểm tra dữ liệu
- Dùng **WS-Security** cho bảo mật
- Bổ sung logging, audit và kiểm soát giao dịch chặt chẽ

**Lý do**: hệ thống lõi ngân hàng cần tính chính xác, an toàn và tuân thủ cao hơn sự linh hoạt.

#### Đối với Microservices mới

Khuyến nghị:

- Dùng **REST**
- Dùng **JSON** làm định dạng dữ liệu chính
- Dùng **HTTPS/TLS** để mã hóa đường truyền
- Dùng **OAuth2/JWT** cho xác thực và ủy quyền
- Dùng **API Gateway** để quản lý truy cập
- Thiết kế **stateless** để dễ scale

**Lý do**: microservices cần tốc độ phát triển, hiệu suất tốt và khả năng mở rộng linh hoạt.

#### Chiến lược tổng thể

- Không nên ép toàn bộ hệ thống dùng chung một giao thức.
- Nên áp dụng mô hình **hybrid**:
  - Legacy giữ SOAP
  - Microservices dùng REST
  - Tích hợp qua lớp gateway hoặc adapter khi cần

## 2.2 Glossary

### SOAP

- **SOAP (Simple Object Access Protocol)**: giao thức web service dựa trên thông điệp, thường dùng XML.
- **WSDL**: tài liệu mô tả dịch vụ, endpoint, phương thức và kiểu dữ liệu.
- **XSD**: schema mô tả cấu trúc và kiểu dữ liệu XML.
- **WS-Security**: chuẩn bảo mật ở mức thông điệp cho SOAP.
- **XML**: định dạng dữ liệu có cấu trúc, chặt chẽ nhưng nặng.
- **Stateful**: dịch vụ có thể lưu trạng thái phiên làm việc.
- **Distributed Transaction**: giao dịch phân tán giữa nhiều hệ thống nhưng vẫn đảm bảo nhất quán.

### REST

- **REST (Representational State Transfer)**: phong cách kiến trúc dùng tài nguyên và HTTP verbs.
- **Resource**: thực thể được truy cập qua URI.
- **Stateless**: mỗi request độc lập, server không giữ trạng thái phiên.
- **JSON**: định dạng dữ liệu nhẹ, phổ biến trong API hiện đại.
- **HTTP Methods**: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.
- **API Gateway**: điểm vào trung tâm cho client truy cập microservices.
- **OAuth2 / JWT**: cơ chế xác thực và ủy quyền phổ biến cho REST API.

## 2.3 Kết luận

Phương án phù hợp nhất cho công ty tài chính này là:

- **SOAP cho Legacy core banking**
- **REST cho Microservices mới**

Lý do chính:

- Legacy ưu tiên **an toàn, chuẩn hóa, tính nhất quán và tuân thủ**
- Microservices ưu tiên **tốc độ phát triển, hiệu suất và mở rộng**

Đây là cách cân bằng đúng giữa yêu cầu của hệ thống lõi và yêu cầu của kênh số hiện đại.
