# Cấu hình Model AI Gemini (Gemini AI Model Configuration)

## 1. Giới thiệu
Tài liệu mô tả cấu hình model Gemini AI mới nhất và cơ chế fallback xoay vòng model / key trong FamilyOS.

## 2. Model Gemini đang sử dụng
Hệ thống hiện cấu hình model mặc định cho toàn bộ các chức năng AI (Trợ lý AI FinAssistant, Quét hóa đơn AI Scanner, Chat gia đình):
- **Model mặc định đang kích hoạt**: `gemini-flash-lite-latest`
  - Tối ưu hóa tốc độ cao, chi phí/hạn mức tối ưu khi gọi API.

## 3. Danh sách Model trong `src/lib/gemini.ts`
Trong mảng `GEMINI_MODELS`:
- Đang kích hoạt:
  1. `gemini-flash-lite-latest`
- Các model dự phòng khác (đang comment tạm thời):
  - `gemini-3.8-flash`
  - `gemini-3.5-flash-lite`
  - `gemini-3-flash-preview`
  - `gemini-3-pro-preview`
  - `gemini-flash-latest`

## 4. Cơ chế chịu lỗi (Smart Model & Key Rotation)
Khi thực hiện yêu cầu AI thông qua hàm `generateSmartContent()`:
1. **Model Rotation**: Thử `selectedModel` (`GEMINI_MODELS[0]`, hiện tại là `gemini-flash-lite-latest`) đầu tiên. Nếu có thêm model dự phòng trong `GEMINI_MODELS` và gặp lỗi quota/endpoint/quá tải, hệ thống tự động thử tiếp các model khác.
2. **Key Shuffling**: Với mỗi model, hệ thống xáo trộn ngẫu nhiên danh sách API Key được cấu hình trong `user_settings` / `app_settings` (`GEMINI_API_KEY`) để chia tải.
3. **Payload Sanitization**: Chỉ đính kèm đối tượng `inlineData` khi có dữ liệu base64 hợp lệ, tránh lỗi schema validation từ các API endpoint mới của Gemini.
