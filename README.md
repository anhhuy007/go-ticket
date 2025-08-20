# TickGo – High-level System Architecture

## 1. Tổng quan

TickGo là nền tảng bán vé sự kiện theo kiến trúc microservices, backend sử dụng Golang, PostgreSQL, Redis, Kafka/NATS, và tích hợp Stripe (hoặc MoMo) cho thanh toán. Mỗi service có thể mở rộng độc lập, giao tiếp chủ yếu qua REST/gRPC và message broker.

---

## 2. Các thành phần chính

### 2.1. API Gateway
- Đầu mối duy nhất cho mobile app/frontend gọi vào backend.
- Chịu trách nhiệm xác thực, định tuyến request, tổng hợp dữ liệu từ nhiều service.

### 2.2. Authentication Service
- Xác thực và quản lý người dùng (JWT, OAuth, social login nếu cần).
- Cung cấp API đăng ký, đăng nhập, refresh token.

### 2.3. Event Service
- Quản lý sự kiện, suất chiếu (event, showtime).
- API: tạo/sửa/xem danh sách sự kiện, chi tiết event.

### 2.4. Inventory/Order Service
- Xử lý logic đặt vé, giữ vé (hold), tạo đơn hàng.
- Đảm bảo không overbook, xử lý concurrency.
- Outbox pattern để phát sự kiện sang broker.

### 2.5. Payment Service
- Tích hợp Stripe/MoMo.
- Tạo payment intent, xác thực thanh toán, nhận webhook.
- Cập nhật trạng thái đơn hàng.

### 2.6. Ticket Service
- Sinh vé sau thanh toán thành công.
- Sinh mã QR, gửi thông tin vé cho user.

### 2.7. Notification Service
- Gửi email, push notification (qua FCM) khi có sự kiện quan trọng (đặt vé, thanh toán, nhắc hold vé sắp hết hạn).

### 2.8. Message Broker (Kafka/NATS)
- Truyền tải event giữa các service (event-driven).
- Ví dụ: OrderService phát event "OrderPaid" → TicketService nhận và tạo vé.

### 2.9. Database & Cache
- **PostgreSQL:** Dữ liệu chính (user, event, order, ticket…).
- **Redis:** Caching, giữ ghế tạm thời (hold seat), session management.

---

## 3. Flow chính (Business Flows)

### 3.1. Đặt vé & Thanh toán
1. Người dùng đăng nhập qua mobile app.
2. Xem danh sách sự kiện, chọn event/showtime.
3. (Nếu có seat map thì chọn ghế, còn không thì chọn số lượng vé)
4. Gửi request đặt vé → Inventory/Order Service giữ vé, tạo đơn hàng trạng thái “pending”.
5. Gửi request thanh toán (Payment Service):
    - Tạo payment intent (Stripe/MoMo).
    - Nhận kết quả thanh toán (webhook).
6. Khi thanh toán thành công, phát event “OrderPaid”.
7. Ticket Service nhận event, sinh vé (QR code), lưu DB, gửi notification cho user.

### 3.2. Đồng bộ & thông báo
- Khi có sự kiện quan trọng (OrderPaid, TicketIssued, PaymentFailed…), Notification Service gửi email/push notification cho user.
- Tất cả event qua broker để đảm bảo durability và retry nếu service down.

---

## 4. Kiến trúc triển khai (Deployment)

- Mỗi service build thành container riêng, deploy trên Kubernetes/Docker Compose.
- Service auto scale (stateless), state lưu ở PostgreSQL/Redis.
- Message broker (Kafka/NATS) chạy cluster để đảm bảo durability.
- API Gateway có thể dùng Traefik, Kong, hoặc custom Go gateway.

---

## 5. Sơ đồ kiến trúc (High-level Diagram)

```mermaid
flowchart LR
  subgraph "Mobile App"
    UI
  end
  UI-->|REST/gRPC|Gateway
  Gateway-->|REST/gRPC|Auth
  Gateway-->|REST/gRPC|Event
  Gateway-->|REST/gRPC|Order
  Gateway-->|REST/gRPC|Payment
  Gateway-->|REST/gRPC|Ticket

  Order-->|events|Broker
  Payment-->|events|Broker
  Broker-->|OrderPaid|Ticket
  Ticket-->|REST/gRPC|Notification

  Auth-->|Postgres|DB1[(PostgreSQL)]
  Event-->|Postgres|DB2[(PostgreSQL)]
  Order-->|Postgres|DB3[(PostgreSQL)]
  Ticket-->|Postgres|DB4[(PostgreSQL)]

  Order-->|Redis|Cache1[(Redis)]
  Payment-->|Stripe|Stripe[(Stripe/MoMo)]
  Notification-->|FCM|FCM[(Firebase Cloud Messaging)]
```

---

## 6. Ưu điểm kiến trúc

- **Scalable**: Mỗi service scale độc lập.
- **Resilient**: Sử dụng broker để tránh mất message, dễ retry.
- **Flexible**: Dễ tích hợp thêm payment, notification, analytics service.
- **Maintainable**: Codebase chia nhỏ, dễ bảo trì.

---

## 7. Công nghệ sử dụng

- **Backend**: Golang (chiếm ưu thế về concurrency, performance)
- **DB**: PostgreSQL, Redis
- **Broker**: Kafka hoặc NATS
- **Payment**: Stripe, MoMo (tùy thị trường)
- **Notification**: FCM, email (SendGrid/Mailgun)
- **Container**: Docker, Kubernetes
- **CI/CD**: Github Actions, ArgoCD (tuỳ chọn)

---

## 8. Mở rộng trong tương lai

- Tích hợp analytics service (ghi nhận hành vi user).
- Thêm chức năng quản lý sự kiện cho promoter.
- Tích hợp AI/ML đề xuất sự kiện, dự báo nhu cầu vé.
- Xác thực vé tại cổng bằng mobile app scan QR.

---
