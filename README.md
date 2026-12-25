# Rikkei DevOps — Module 05 / Session 09 / Exercise 01

Thực hành phân tích lỗi cấu trúc GitLab CI YAML và môi trường Gradle/Java khi build QuickBite `user-service`.

## Nguồn dự án

- Repository gốc: [md05_ss05_bai_04](https://github.com/ng-trng-phcc/md05_ss05_bai_04)
- Commit nguồn đã xác minh: `5734a76ee28cc9a4fd164294fc3ac2b0080b2b9a`
- Service: `user-service`; Spring Boot `4.1.0`; Java toolchain `17`; Gradle Wrapper `9.5.1`.
- `gradlew` trong commit gốc có Git mode `100644`, chưa được đánh executable.

## Cấu hình được cung cấp và nguyên nhân lỗi

`docs/legacy/gitlab-ci.yml` giữ nguyên cấu hình ban đầu:

```yaml
stages:
  build_app

build_job:
  stage: build_app
  script:
    - ./gradlew clean build -x test
```

1. `stages: build_app` hợp lệ theo cú pháp YAML tổng quát, nhưng `stages` được parse thành scalar string thay vì list. GitLab CI yêu cầu danh sách stage: `stages: [build_app]` hoặc block list. YAML parse thành công không đảm bảo schema GitLab CI hợp lệ.
2. Không khai báo `image`. Điều này không phải lỗi cú pháp và không phải luôn luôn lỗi schema; runner có thể dùng default image cấu hình sẵn. Tuy vậy default không bảo đảm có Java 17/Gradle, nên môi trường build không tái lập được.
3. Lỗi bổ sung: wrapper script upstream không executable (`100644`). `chmod +x ./gradlew` xử lý việc này trước khi chạy build.

## Cấu hình cuối

```yaml
image: gradle:9.5.1-jdk17@sha256:1d769ab80e82b12346e106ad8536a8f659d02167089bebef44448311ee6fb16f

stages:
  - build_app

build_job:
  stage: build_app

  before_script:
    - java -version
    - chmod +x ./gradlew
    - ./gradlew --version

  script:
    - ./gradlew clean build -x test

  artifacts:
    paths:
      - build/libs/
    expire_in: 3 days
    when: on_success
```

`stages` khai báo thứ tự pipeline; `stage` gán `build_job` vào `build_app`; `script` là lệnh runner thực thi. `image` chọn container build Java/Gradle rõ ràng. `before_script` hiển thị Java, bảo đảm wrapper executable và in phiên bản Gradle Wrapper. Tag official `gradle:9.5.1-jdk17` được xác minh trực tiếp bằng Registry API (HTTP 200; có linux/amd64) và pin bằng index digest; image cung cấp JDK 17, nhưng `./gradlew` vẫn quyết định dùng distribution 9.5.1 của dự án.

Lệnh bắt buộc được giữ nguyên: `./gradlew clean build -x test`. `clean` dọn output cũ; `build` chạy build lifecycle; `-x test` loại task test. Vì vậy build thành công không chứng minh Unit Tests đã chạy/pass. CI production thường cần chạy test bắt buộc; Session 07 Exercise 03 đã thực hành gate Unit Test riêng. Artifacts là tính năng bổ sung, cấu hình giữ `build/libs/` trong ba ngày sau job thành công.

## Kết quả xác minh

- **Local workstation:** Eclipse Temurin `17.0.21.1+2`; Gradle Wrapper `9.5.1`; `./gradlew clean build -x test` hoàn tất `BUILD SUCCESSFUL`.
- Executable Spring Boot JAR: `build/libs/user-service.jar`, 64 MB; manifest chỉ ra Spring Boot `4.1.0` và `com.quickbite.user_service.UserServiceApplication`. JAR plain thứ hai không phải executable Boot archive.
- **GitLab CI Lint:** bản gốc bị từ chối với diagnostic `1 stages config should be an array of strings or a nested array of strings up to 10 levels deep`; cấu hình cuối static lint thành công. Dry-run bị chặn bởi thông báo thật `Identity verification is required in order to run CI jobs`.
- **GitLab pipeline:** GitLab tạo pipeline thật cho commit gốc (ID `3247235383`), stages-only (ID `3247236753`) và final config (ID `3247242823`), đều failed trước khi job khởi chạy do tài khoản cần identity verification. Jobs API trả danh sách rỗng; chưa có remote build log/artifact. Không khẳng định GitLab build thành công.
- GitLab execution và GitHub submission là hai nền tảng khác nhau: GitLab kiểm tra/thực thi `.gitlab-ci.yml`; GitHub chỉ host source cuối. Chỉ push file lên GitHub không tự làm GitLab chạy CI. Không dùng GitHub Actions thay thế.
- **Hardening đã được phê duyệt trong bản sao:** database username/password và JWT key nay bắt buộc từ environment; mật khẩu bootstrap seed lấy từ `QUICKBITE_BOOTSTRAP_PASSWORD`. File nguồn upstream và repository gốc không bị sửa. Không đưa secret thật vào CI này vì build/package không khởi chạy ứng dụng hay database.
- **Public audit:** đã chạy secret scan sau hardening, không tìm thấy token, private key hay các giá trị hard-coded đã loại bỏ. GitHub repository này đã được tạo public sau audit.

## Tái hiện local

Yêu cầu JDK 17 và kết nối để Wrapper tải Gradle 9.5.1 cùng dependency nếu cache chưa có:

```bash
chmod +x ./gradlew
java -version
./gradlew --version
./gradlew clean build -x test
find build/libs -maxdepth 1 -type f -name '*.jar' -print
```

Không cần cài Gradle global nếu Wrapper đầy đủ. `gradle/wrapper/gradle-wrapper.jar` phải tiếp tục được theo dõi bởi Git.

Khi chạy ứng dụng (không cần cho bước build/package này), cần cấp `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET_KEY`, `QUICKBITE_BOOTSTRAP_PASSWORD` qua secret manager/environment an toàn.

## Tài liệu và bằng chứng

- [Báo cáo troubleshooting](docs/troubleshooting-report.md)
- [Nghiên cứu tài liệu chính thức](docs/research-notes.md)
- [Lệnh đã thực thi](homework/session_09/exercise_01/linux_commands.txt)
- GitLab project: [ng-trng-phcc/md05_ss09_bai_01](https://gitlab.com/ng-trng-phcc/md05_ss09_bai_01).
- Final pipeline (failed before any job because identity verification is required): [3247242823](https://gitlab.com/ng-trng-phcc/md05_ss09_bai_01/-/pipelines/3247242823). Original schema failure pipeline: [3247235383](https://gitlab.com/ng-trng-phcc/md05_ss09_bai_01/-/pipelines/3247235383).
- Ảnh desktop không được đưa vào vì dedicated workspace capture bị lẫn nội dung ngoài assignment; không có screenshot nào được tuyên bố là bằng chứng. Actual Lint results/pipeline URLs, lệnh và log build local được tài liệu hóa bằng văn bản.

## GitLab

GitLab username: `ng-trng-phcc`. GitLab project URL: https://gitlab.com/ng-trng-phcc/md05_ss09_bai_01. Final pipeline URL: https://gitlab.com/ng-trng-phcc/md05_ss09_bai_01/-/pipelines/3247242823. GitLab static CI Lint hợp lệ; hosted execution đang bị GitLab chặn bởi identity verification. GitHub repository public không tự chạy `.gitlab-ci.yml`.
