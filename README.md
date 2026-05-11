# Bài tập 2 - Quản lý Dependency cho Module Dược phẩm

## Phần 1 - Phân tích

Trong Spring Boot, các thư viện thuộc hệ sinh thái Spring thường không cần ghi rõ version vì project đã dùng Spring Boot Gradle Plugin và `io.spring.dependency-management`. Spring Boot cung cấp BOM (Bill of Materials) để quản lý bộ phiên bản tương thích giữa các thư viện.

Nhờ đó, khi khai báo `implementation 'org.springframework.boot:spring-boot-starter-validation'`, Gradle sẽ lấy version phù hợp với version Spring Boot đang dùng, tránh lỗi lệch phiên bản giữa các thư viện.

## Phần 2 - Thực thi

File `build.gradle` đã khai báo đúng:

```gradle
implementation 'org.springframework.boot:spring-boot-starter-validation'
compileOnly 'org.projectlombok:lombok'
annotationProcessor 'org.projectlombok:lombok'
```

`implementation` dùng cho thư viện cần có khi compile và runtime. Lombok chỉ cần khi biên dịch để sinh code nên dùng `compileOnly` kết hợp `annotationProcessor`.
