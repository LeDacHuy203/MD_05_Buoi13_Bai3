# Bài 3 — Vận dụng chuyên sâu: "Đứng trên vai người khổng lồ (Import Template)"

## 1. Mục tiêu & Tình huống nghiệp vụ
- Cài đặt Dashboard giám sát JVM cực nhanh bằng Template ID từ cộng đồng **Grafana Labs**.
- Giám sát 5 thông số cốt lõi của ứng dụng Spring Boot trước khi Launch: **Heap Memory**, **Non-Heap**, **Garbage Collection time**, **Thread count**, và **HTTP request latency**.
- Xác định nguyên nhân và khắc phục lỗi `No data` khi biến `application` bị trống trên Dashboard.

---

## 2. Cấu trúc thư mục

```text
Bai3/
├── .gitignore
├── README.md
├── docker-compose.yml                # Cụm Prometheus + Grafana + Node Exporter
├── prometheus.yml                    # Cấu hình scrape_configs
├── spring-boot-config/
│   └── application.yml               # Cấu hình Spring Boot Actuator + metrics tags
└── screenshots/
    └── bai3-jvm-4701-import.png      # Ảnh chụp Dashboard 4701 sau khi Import
```

---

## 3. Thao tác Import Template Dashboard ID `4701` (`JVM (Micrometer)`)

1. Khởi chạy cụm giám sát:
   ```bash
   docker compose up -d
   ```
2. Truy cập Grafana tại `http://localhost:3000` (đăng nhập `admin` / `admin`) và đảm bảo đã kết nối Data Source **Prometheus** tới `http://prometheus:9090`.
3. Trên menu bên trái, chọn **Dashboards** → bấm **New** → chọn **Import**.
4. Tại ô **Import via grafana.com**, nhập ID **`4701`** (*JVM (Micrometer)*) → bấm **Load**.
5. Tại mục chọn Data Source ở gần cuối màn hình, chọn **Prometheus** → bấm **Import**.

### Minh chứng sau khi Import thành công

![JVM Micrometer Dashboard 4701](./screenshots/bai3-jvm-4701-import.png)

---

## 4. Phân tích 3 biểu đồ quan trọng nhất cho ứng dụng Java / Spring Boot

### 4.1. JVM Heap Memory (`JVM Heap` — `jvm_memory_used_bytes{area="heap"}`)
- **Ý nghĩa:** Đo dung lượng bộ nhớ Heap đang sử dụng (Eden, Survivor, Old Gen — nơi cấp phát toàn bộ Object Java) so với mức đã cấp (`committed`) và giới hạn trần (`max` từ `-Xmx` / `-XX:MaxRAMPercentage`).
- **Cách nhận biết sự cố:**
  - **Bình thường:** Đồ thị có dạng **răng cưa đều** (tăng dần khi xử lý request rồi tụt về mức đáy ổn định sau mỗi lần GC).
  - **Bất thường:** Đáy răng cưa **tăng dần không giảm về mức cũ** → dấu hiệu **Memory Leak**, sẽ dẫn đến `OutOfMemoryError: Java heap space` hoặc bị Kubernetes `OOMKilled`.

### 4.2. Garbage Collection — GC Pause Duration & Count (`jvm_gc_pause_seconds_*`)
- **Ý nghĩa:** Đo tần suất và thời gian **Stop-The-World (STW)** khi JVM tạm dừng các application thread để thu gom rác (Young GC / Full GC).
- **Cách nhận biết sự cố:**
  - Nếu thời gian pause tăng cao (VD: > 200ms–500ms) hoặc GC chạy dày đặc liên tục (**GC Thrashing**), toàn bộ ứng dụng bị khựng → **HTTP request latency (p95/p99) tăng vọt**, gây timeout hàng loạt từ phía client / API Gateway.

### 4.3. JVM Threads (`jvm_threads_live_threads`, `jvm_threads_states_threads`)
- **Ý nghĩa:** Theo dõi tổng số thread đang sống (`live`), mức đỉnh (`peak`) và phân bố trạng thái (`RUNNABLE`, `WAITING`, `TIMED_WAITING`, `BLOCKED`).
- **Cách nhận biết sự cố:**
  - Số `live` tăng liên tục không giảm → **Thread Leak** (tạo thread/executor không kiểm soát hoặc không đóng tài nguyên).
  - Số `BLOCKED` tăng đột biến → tắc nghẽn đồng bộ hóa (`synchronized` / lock contention) hoặc cạn DB connection pool (**HikariCP**), kéo theo độ trễ HTTP tăng mạnh.

*(Ghi chú thêm: **Non-Heap / Metaspace** giúp phát hiện leak ClassLoader / dynamic proxy tránh `OutOfMemoryError: Metaspace`, còn **HTTP Request Latency** (`http_server_requests_seconds`) phản ánh trực tiếp trải nghiệm người dùng cuối.)*

---

## 5. Giải đáp câu bẫy: Lỗi `No data` & biến `application` trống rỗng

### Nguyên nhân
- Dashboard `4701` khai báo biến lọc (Template Variable) **`application`** trên đầu trang bằng truy vấn:
  ```promql
  label_values(jvm_memory_used_bytes, application)
  ```
- Tất cả các panel bên trong đều lọc dữ liệu theo `{application="$application"}`.
- Mặc định, Spring Boot Actuator (`/actuator/prometheus`) **không tự gắn label `application`** vào các metrics xuất ra → Prometheus không có label này → dropdown `Application` trống (hoặc hiện nguyên chuỗi `${spring.application.name}` như ảnh trên) và toàn bộ Dashboard báo **`No data`**.

### Cách khắc phục
Bổ sung dòng **`application: ${spring.application.name}`** vào mục `management.metrics.tags` trong file `application.yml` của Spring Boot (xem mẫu đầy đủ tại [spring-boot-config/application.yml](./spring-boot-config/application.yml)):

```yaml
spring:
  application:
    name: ecommerce-api

management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  metrics:
    tags:
      application: ${spring.application.name}
```

Sau khi khởi động lại ứng dụng Spring Boot và cấu hình Prometheus scrape `/actuator/prometheus`, mỗi metric sẽ có thêm label `application="ecommerce-api"`, dropdown trên Grafana tự động hiện tên ứng dụng và toàn bộ biểu đồ sẽ hiển thị dữ liệu.
