# Ghi chú nghiên cứu chính thức — GitLab CI/CD và Gradle

Ngày tra cứu: 25-12-2026.

## Kết luận áp dụng

- `stages` là danh sách có thứ tự ở cấp pipeline. Viết `stages: build_app` tạo YAML scalar chuỗi, không phải danh sách GitLab cần; dạng đúng là `stages: [build_app]` hoặc block list `stages:\n  - build_app`.
- YAML có thể parse được nhưng cấu hình vẫn không hợp lệ theo schema GitLab. CI Lint là phép kiểm tra thích hợp vì kiểm tra cả cú pháp lẫn logic cấu hình; simulation còn kiểm tra việc tạo pipeline.
- `stage` gán job vào một stage đã khai báo. Các stage chạy tuần tự; các job cùng stage có thể song song.
- `script` là lệnh runner thực thi. `before_script` chạy trước `script` trong job và phù hợp để in phiên bản, chuẩn bị quyền thực thi.
- `image` chọn container image của job với Docker executor; nếu không khai báo, runner dùng image mặc định cấu hình tại runner. GitLab-hosted Linux runner hiện ghi mặc định `ruby:3.1`, không đảm bảo có Java/Gradle.
- GitLab-hosted Linux jobs dùng VM cô lập và ephemeral, Docker Engine cùng `docker+machine` executor; image được chọn bằng `image:` trong CI. Đây khác Shell executor: Shell chạy lệnh trực tiếp trên máy cài runner, phải cài dependency trên host và cách ly hạn chế hơn.
- Docker Hub Official Image xác nhận `library/gradle` là image chính thức. Danh sách tag hiện hành không liệt kê mọi tag cũ; không thể dùng việc không xuất hiện để kết luận tag không tồn tại. Kiểm tra trực tiếp Registry API xác nhận cả `9.5.1-jdk17` và `9.9.4-jdk17` đều HTTP 200. Chọn chính xác `9.5.1-jdk17` theo candidate của đề.
- Registry manifest cho image được chọn `gradle:9.5.1-jdk17`: multi-platform index `sha256:1d769ab80e82b12346e106ad8536a8f659d02167089bebef44448311ee6fb16f`; manifest `linux/amd64` `sha256:c82c99b03b1a30654e32d2fd7cf9c77b48c7c07afdd955fe508daade3ce5f7a2`. Annotation version `9.5.1-jdk17`, source `gradle/docker-gradle`, base `eclipse-temurin:17-jdk-resolute`. Pin image theo tag và index digest.
- Gradle Wrapper trong source chỉ định Gradle `9.5.1`. Wrapper là thành phần chọn/cài Gradle distribution của dự án; không cần Gradle global nếu Wrapper đầy đủ (`gradlew`, `gradle-wrapper.jar`, properties) và Java phù hợp. Image Gradle cung cấp môi trường build nhưng `./gradlew` vẫn quyết định dùng 9.5.1.
- Gradle 9.5.1 chạy được trên Java 17 (bảng Gradle: Gradle từ 7.3 hỗ trợ chạy trên Java 17). Source cấu hình Java toolchain 17.
- `gradlew` gốc có mode Git `100644`; shell script không executable. `chmod +x ./gradlew` giải quyết quyền thực thi mà không thay đổi nội dung wrapper; CI cũng làm việc này để build bền vững trên checkout.
- `clean` xóa build output cũ; `build` chạy lifecycle build đã cấu hình; `-x test` loại trừ task `test`. Build đóng gói thành công không chứng minh Unit Test đã chạy/pass.

## Trạng thái xác minh trong môi trường này

- Source local và commit `5734a76ee28cc9a4fd164294fc3ac2b0080b2b9a` được xác minh; checkout ban đầu không có thay đổi và không bị sửa.
- Local build thực tế chạy dưới Eclipse Temurin Java `17.0.21.1+2`, Gradle Wrapper `9.5.1`; `./gradlew clean build -x test` trả `BUILD SUCCESSFUL` và tạo `build/libs/user-service.jar` (64 MB). Manifest xác nhận Spring Boot `4.1.0` và `Start-Class: com.quickbite.user_service.UserServiceApplication`.
- `glab` chính thức phiên bản `1.141.0` đã được cài ở `~/.local/bin/glab`, nhưng `glab auth status` cho biết không có token; REST user API trả `401 Unauthorized`, SSH GitLab không xác thực. Anonymous request tới endpoint CI Lint toàn cục trả `404 Not Found`; do đó chưa có kết quả GitLab CI Lint theo project, chưa có tên user GitLab, project, pipeline hay job được xác minh.
- Không dùng GitHub Actions thay thế và không khẳng định đã có GitLab pipeline.

## Tài liệu chính thức

1. [GitLab CI/CD YAML syntax](https://docs.gitlab.com/ci/yaml/) — global/job keywords; `stages`, `stage`, `image`, `script`, `before_script`, artifacts.
2. [GitLab CI/CD jobs](https://docs.gitlab.com/ci/jobs/) — job yêu cầu `script` hoặc `trigger`, logs và trạng thái job.
3. [GitLab CI Lint](https://docs.gitlab.com/ci/yaml/lint/) — xác thực schema/syntax và mô phỏng pipeline.
4. [GitLab CI Lint API](https://docs.gitlab.com/api/lint/) — POST `/projects/:id/ci/lint`, `content`, `dry_run`, `include_jobs`; project context cần thiết cho lint theo project.
5. [GitLab CLI](https://docs.gitlab.com/cli/) và [`glab ci lint`](https://docs.gitlab.com/cli/ci/lint/) — CLI chính thức và lệnh lint.
6. [Docker executor](https://docs.gitlab.com/runner/executors/docker/) — job container, image trong YAML override default trong runner config.
7. [GitLab-hosted Linux runners](https://docs.gitlab.com/ci/runners/hosted_runners/linux/) — VM ephemeral, Docker Engine, `docker+machine`, runner tags, image mặc định.
8. [GitLab Shell executor](https://docs.gitlab.com/runner/executors/shell/) — lệnh chạy trên runner host, dependency phải có trên host, isolation hạn chế.
9. [GitLab pipeline debugging](https://docs.gitlab.com/ci/debugging/) — validation, logs, pin dependencies và lỗi identity verification thực tế.
10. [Gradle Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html) — Wrapper là cách khuyến nghị, phiên bản phân phối nằm ở properties, cần commit wrapper JAR.
11. [Gradle Java compatibility](https://docs.gradle.org/current/userguide/compatibility.html) — Java 17 được Gradle 7.3+ hỗ trợ để chạy Gradle.
12. [Gradle Docker Official Image](https://hub.docker.com/_/gradle) — maintainer Gradle, danh sách tag Java 17 và kiến trúc.
