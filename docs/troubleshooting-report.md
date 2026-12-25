# Báo cáo xử lý sự cố — GitLab CI/CD YAML và Gradle

## Phạm vi và nguồn

Bài thực hành dùng QuickBite `user-service` từ `https://github.com/ng-trng-phcc/md05_ss05_bai_04`, commit `5734a76ee28cc9a4fd164294fc3ac2b0080b2b9a`. Source local ban đầu sạch; repository nguồn không bị sửa. Java toolchain của project là 17, Spring Boot `4.1.0`, Wrapper Gradle `9.5.1`.

## Lỗi 1 — `stages` khai báo sai kiểu

### Bản gốc (được lưu nguyên văn trong `docs/legacy/gitlab-ci.yml`)

```yaml
stages:
  build_app

build_job:
  stage: build_app
  script:
    - ./gradlew clean build -x test
```

### Phân tích

Theo YAML, `stages: build_app` hợp lệ về cú pháp và được parse thành scalar/string `"build_app"`; không phải mọi YAML parser đều báo lỗi. Tuy nhiên GitLab CI yêu cầu keyword toàn cục `stages` là danh sách stage có thứ tự. Dạng đúng:

```yaml
stages:
  - build_app
```

`build_job.stage` tham chiếu tên stage đã khai báo. Nếu GitLab từ chối schema khi tạo pipeline thì runner chưa chạy job, nên không có job log cho lỗi đó.

### Diagnostic thực tế

Sau khi xác thực GitLab và tạo private project, chạy `glab ci lint docs/legacy/gitlab-ci.yml -R ng-trng-phcc/md05_ss09_bai_01`; server trả file invalid với diagnostic thực tế: `1 stages config should be an array of strings or a nested array of strings up to 10 levels deep`. Đây là schema validation failure ở keyword `stages`, trước khi runner thực thi job. Cùng API lint trả bản cuối hợp lệ. Ban đầu anonymous global endpoint 404/REST user 401 trước khi auth; sau đó đã lấy lint theo project thành công.

## Lỗi 2 — thiếu môi trường build tường minh

File gốc không khai báo `image`. Việc thiếu image không tự thân là lỗi YAML/schema. Với Docker executor, runner dùng image trong job YAML hoặc fallback đến image mặc định runner. GitLab-hosted Linux runner hiện tài liệu hóa default `ruby:3.1`, không bảo đảm Java 17/Gradle. Docker executor chạy job trong container; Shell executor chạy lệnh trực tiếp trên runner host, phụ thuộc phần mềm host và hạn chế isolation hơn.

Image được chọn sau khi kiểm tra danh sách Docker Official Image và Registry manifest:

```yaml
image: gradle:9.5.1-jdk17@sha256:1d769ab80e82b12346e106ad8536a8f659d02167089bebef44448311ee6fb16f
```

Registry API trả HTTP 200 cho chính xác tag `9.5.1-jdk17`; index digest có manifest linux/amd64 `sha256:c82c99b03b1a30654e32d2fd7cf9c77b48c7c07afdd955fe508daade3ce5f7a2`. Tag cũ không nằm trong danh sách hiện hành của Docker Hub overview nhưng vẫn tồn tại trong Registry, vì vậy dùng kiểm tra manifest để quyết định. Wrapper của project vẫn tải/chạy Gradle `9.5.1`; Gradle cài sẵn trong image không thay thế phiên bản Wrapper.

## Lỗi bổ sung — quyền chạy Gradle Wrapper

Source upstream ghi `gradlew` Git mode `100644` (filesystem mode ban đầu `0644`). Gọi trực tiếp `./gradlew` có thể gặp `Permission denied`; đây là vấn đề độc lập với Java/image. Đã chạy `chmod +x ./gradlew` trong bản làm bài, và CI chạy lệnh này trong `before_script`. Chưa có log GitLab nào để khẳng định đã quan sát lỗi permission từ runner.

## Vai trò keyword

- `stages`: danh sách có thứ tự của pipeline; stage sau chạy sau khi stage trước thành công.
- `stage`: gán job vào một stage được khai báo.
- `script`: lệnh build/test/deploy runner thực thi.
- `image`: container image của job (đối với Docker executor), chọn môi trường phụ thuộc.
- `before_script`: lệnh chuẩn bị trước `script`, ở đây in Java, sửa executable bit và in Wrapper version.

## Java và build command

Gradle 9.5.1 hỗ trợ chạy trên Java 17; source dùng Java toolchain 17. Lệnh yêu cầu được giữ nguyên:

```bash
./gradlew clean build -x test
```

`clean` dọn output cũ, `build` chạy lifecycle build, `-x test` loại task `test`. Do loại test, kết quả đóng gói **không phải** xác nhận Unit Tests đã chạy hoặc pass. Với CI production, test bắt buộc thường phải chạy trước packaging/deploy; Session 07 Exercise 03 đã thực hành gate test riêng.

## Kết quả local đã quan sát

- Java: Eclipse Temurin `17.0.21.1+2`.
- Gradle Wrapper: `9.5.1`.
- Lệnh chính xác trên: `BUILD SUCCESSFUL`.
- Application archive: `build/libs/user-service.jar`, 64 MB; JAR chứa `org/springframework/boot/loader/launch/JarLauncher.class`, `Start-Class: com.quickbite.user_service.UserServiceApplication`, Spring Boot `4.1.0`.
- Project còn sinh `build/libs/user_service-0.0.1-SNAPSHOT-plain.jar` (73 KB), không phải executable Boot archive.
- Tests bị exclude theo yêu cầu; không khẳng định test pass.

## Trạng thái GitLab

`glab` 1.141.0 đã cài và sau local device login đã xác thực thành user `ng-trng-phcc`. Project private `https://gitlab.com/ng-trng-phcc/md05_ss09_bai_01` tồn tại, có hosted Linux shared runners online và `shared_runners_enabled=true`. Actual CI Lint results:

- Bản lỗi: invalid, diagnostic chính xác `1 stages config should be an array of strings or a nested array of strings up to 10 levels deep`.
- Bản stages-only (commit `851f40e`): cấu hình YAML lint tĩnh hợp lệ; pipeline `3247236753` failed tại thời điểm tạo, `started_at=null`, `duration=null`, Jobs API `[]`. Dry-run Lint cho pipeline simulation trả: `Identity verification is required in order to run CI jobs`.
- Bản invalid có pipeline thật `3247235383` với cùng dấu hiệu (failed ngay, chưa start, không job); nguyên nhân schema đã được CI Lint trả rõ ở trên.
- Không có runner identity/executor, image runtime, Java/Gradle remote log, build artifact hay artifact download vì không runner job nào được tạo. Không quan sát intermediate runtime error nào; không tạo lỗi giả.

## Trạng thái cập nhật sau khi hoàn tất final push

Final environment config được xác thực static Lint thành công. Pipeline cuối `3247242823`, URL `https://gitlab.com/ng-trng-phcc/md05_ss09_bai_01/-/pipelines/3247242823`, commit `fd44c93a961b7933a07d693790f096b3b98e543e`; trạng thái `failed`, `started_at=null`, Jobs API rỗng. `glab ci lint --dry-run --include-jobs` trả `Identity verification is required in order to run CI jobs`. GitLab account cần hoàn tất identity verification trước hosted CI compute; đây là blocker account/compute, không phải lỗi `.gitlab-ci.yml`. Các bước local build đã pass, nhưng remote CI không được báo PASS.

Không có runner identity/executor, image/Java/Gradle remote log, job ID hoặc artifact. Screenshots không được lưu vì dedicated workspace capture bị nhiễm nội dung desktop ngoài task; không đính kèm ảnh giả. Actual Lint results, pipeline status và URL được ghi từ API/CLI thật. Không dùng local build để tuyên bố GitLab PASS, không dùng GitHub Actions thay thế, không mua compute hoặc cài runner riêng.

## Cổng kiểm tra thông tin nhạy cảm trước khi public

Kiểm tra source nguyên bản phát hiện `src/main/resources/application.yml` có giá trị mặc định dạng credential cho database và một JWT signing-key fallback; `DataSeeder.java` cũng có mật khẩu mẫu cố định. Sau khi được chủ dự án cho phép hardening, bản sao submission đã bỏ DB username/password defaults, bỏ JWT key fallback, và chuyển mật khẩu seed sang biến bắt buộc `QUICKBITE_BOOTSTRAP_PASSWORD`. `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET_KEY` cũng bắt buộc từ environment. Chỉ hai file cấu hình/runtime trên được chỉnh; repository gốc không bị sửa. Secret scan sau chỉnh không tìm thấy token, private key hoặc các giá trị hard-coded đã loại bỏ. Không có GitHub/GitLab PAT, SSH private key hay token đăng nhập trong bản sao.

Hardening này là ngoại lệ có chủ đích đối với yêu cầu preserve application config; business logic còn lại và luồng seed được giữ nguyên. App startup/local runtime cần cung cấp DB/JWT/bootstrap environment variables an toàn. Sau khi audit qua, GitHub submission repository đã được tạo public.

## Tài liệu liên quan

- Nghiên cứu và liên kết tài liệu chính thức: [`research-notes.md`](research-notes.md).
- Lệnh workstation đã thực thi: [`../homework/session_09/exercise_01/linux_commands.txt`](../homework/session_09/exercise_01/linux_commands.txt).
