# VietAI Android - bản MVP

Bản khởi đầu Android bằng Kotlin + Jetpack Compose.

## Tính năng hiện có
- Giao diện tiếng Việt, nền đen/tím.
- Chat với dịch vụ hỗ trợ chuẩn OpenAI Chat Completions.
- Cài đặt API Key, endpoint và tên mô hình.
- Lưu cấu hình API cục bộ trên điện thoại.

## Tạo APK bằng Android Studio
1. Giải nén ZIP.
2. Mở thư mục `VietAI-Android` trong Android Studio.
3. Chờ Gradle đồng bộ.
4. Chọn Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK ở `app/build/outputs/apk/debug/app-debug.apk`.

## Cấu hình mặc định
Endpoint: `https://api.openai.com/v1/chat/completions`
Model: `gpt-4o-mini`
Nhập API Key hợp lệ trong nút Cài đặt.

## Chưa có trong bản MVP
Tạo ảnh, đọc PDF/tệp, tìm kiếm web, giọng nói, đăng nhập/đồng bộ và backend riêng. Bản hiện tại gọi API trực tiếp từ thiết bị; không nên phân phối APK rộng rãi với API Key cá nhân lưu sẵn.
