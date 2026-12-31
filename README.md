# Bài 2: Bật Radar cho Spring Boot (Actuator)

Dự án cũ được dùng: `payment-service` (Spring Boot 4.2.0, Java 21, Gradle).

## 1. Thêm dependency vào `build.gradle`

File [build.gradle](build.gradle):

```groovy
dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-actuator'
	runtimeOnly 'io.micrometer:micrometer-registry-prometheus'
}
```

- `spring-boot-starter-actuator`: cung cấp các endpoint `/actuator/*` và tự thu thập số liệu CPU, Heap Memory, HTTP...
- `micrometer-registry-prometheus`: chuyển số liệu sang định dạng text của Prometheus.

Không cần ghi version vì Spring Boot đã quản lý sẵn.

## 2. Cấu hình `application.yml`

File [application.yml](src/main/resources/application.yml) (thay cho `application.properties` cũ):

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,prometheus
        exclude: shutdown,env
  endpoint:
    shutdown:
      access: none
    env:
      access: none
```

- `include`: chỉ mở `health` và `prometheus`. Endpoint không có trong danh sách sẽ không truy cập được qua HTTP. Không dùng `"*"`.
- `exclude`: luôn thắng `include`, nên nếu sau này ai đó đổi `include` thành `"*"` thì `shutdown` và `env` vẫn bị chặn.
- `access: none`: tắt hẳn endpoint. Với Spring Boot trước 3.4, dùng `enabled: false` thay thế.

Vì sao nguy hiểm: `/actuator/shutdown` cho phép tắt ứng dụng từ xa, `/actuator/env` có thể làm lộ cấu hình hệ thống.

## 3. Bẫy: dependency còn thiếu

Dependency còn thiếu là **`io.micrometer:micrometer-registry-prometheus`**.

Nếu chỉ có `spring-boot-starter-actuator`:

- `/actuator/metrics` (nếu được expose) trả về JSON, Prometheus không đọc được.
- `/actuator/prometheus` không được tạo ra. Khi chạy thử, endpoint này trả về `404`, dù đã khai báo trong `include`.

## 4. Kết quả chạy thử

| Request | Chỉ có Actuator | Có thêm registry Prometheus |
|---|---|---|
| `GET /actuator/health` | 200 | 200 |
| `GET /actuator/prometheus` | **404** | **200**, `text/plain;version=0.0.4` |
| `GET /actuator/env` | 404 | 404 |
| `POST /actuator/shutdown` | 404 | 404 |

Trích dữ liệu từ `/actuator/prometheus`:

```text
process_cpu_usage 0.05740770677796721
jvm_memory_used_bytes{area="heap",id="G1 Eden Space"} 1.4680064E7
jvm_memory_used_bytes{area="heap",id="G1 Old Gen"} 1.3177344E7
jvm_memory_max_bytes{area="heap",id="G1 Old Gen"} 4.139778048E9
```

## 5. Cách chạy

```bash
./gradlew bootRun
curl http://localhost:8080/actuator/prometheus
```
