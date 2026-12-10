# Bài 2: Bật Radar cho Spring Boot (Actuator)

Ứng dụng bật `/actuator/prometheus` để Prometheus scrape số liệu ở định dạng text chuẩn.

Dependency bắt buộc để xuất số liệu Prometheus là:

```gradle
runtimeOnly 'io.micrometer:micrometer-registry-prometheus'
```

Chỉ thêm `spring-boot-starter-actuator` là chưa đủ để xuất định dạng Prometheus; cần Micrometer Prometheus registry ở trên. Cấu hình chỉ expose `health` và `prometheus`, đồng thời không expose và vô hiệu hóa `env`/`shutdown`.
