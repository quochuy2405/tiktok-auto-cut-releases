# TikTok Video Cut Pro - Danh sách tính năng, cài đặt và cách dùng

## 1) Danh sách tính năng

### 1.1 Xưởng ghép video
- Ghép video từ 3 nguồn theo mẫu.
- Cấu hình công thức nguồn và thời lượng.
- Ước tính số video có thể xuất.
- Xuất batch nhiều video theo cấu hình.
- Tùy chọn bật filter trước khi ghép.
- Output nhận được:
  - Bộ video thành phẩm đã ghép theo đúng mẫu và thư mục output đã chọn.
- Giải quyết vấn đề gì:
  - Giảm thời gian dựng thủ công khi cần sản xuất nhiều video cùng format.

### 1.2 Dọn video
- Phân tích 1 video để phát hiện đoạn cần cắt.
- Đề xuất đoạn cắt theo mốc thời gian (start/end, lý do, điểm ưu tiên).
- Cho phép bật/tắt từng đoạn cắt trước khi xuất.
- Hỗ trợ tiêu chí nhận diện tùy chỉnh.
- Xuất video sau khi duyệt lại danh sách cắt.
- Output nhận được:
  - 1 video sạch hơn sau khi loại các đoạn lặp, ngập ngừng hoặc kém mượt.
- Giải quyết vấn đề gì:
  - Tăng chất lượng nội dung nói và giữ nhịp video tự nhiên trước khi đăng.

### 1.3 Phòng tạo bộ lọc
- Chỉnh các thông số filter (độ mịn, sáng, tương phản, màu, v.v.).
- Preview trước/sau để so sánh trực quan.
- Lưu preset filter để dùng lại.
- Sửa/xóa preset đã lưu.
- Output nhận được:
  - Preset filter cá nhân hóa và video preview để kiểm tra nhanh.
- Giải quyết vấn đề gì:
  - Đảm bảo màu sắc/hình ảnh đồng nhất giữa nhiều video mà không cần chỉnh lại từ đầu.

### 1.4 Quản lý mẫu
- Tạo và lưu mẫu ghép video.
- Chỉnh sửa mẫu có sẵn.
- Đặt mẫu mặc định.
- Xóa mẫu không còn sử dụng.
- Output nhận được:
  - Bộ template sẵn dùng cho các kịch bản ghép video lặp lại.
- Giải quyết vấn đề gì:
  - Chuẩn hóa quy trình sản xuất và hạn chế sai sót cấu hình giữa các lần xuất.

### 1.5 Cài đặt hệ thống
- Kiểm tra cập nhật ứng dụng.
- Cập nhật phiên bản khi có bản phát hành mới.
- Output nhận được:
  - Ứng dụng ở phiên bản mới nhất với các bản sửa lỗi/tính năng mới.
- Giải quyết vấn đề gì:
  - Giảm rủi ro lỗi do phiên bản cũ và đảm bảo trải nghiệm ổn định.

### 1.6 Tiện ích chung
- Giao diện kéo-thả video.
- Hiển thị tiến trình xử lý theo từng bước.
- Thông báo lỗi rõ ràng để dễ xử lý.
- Output nhận được:
  - Quy trình thao tác rõ ràng, biết trạng thái xử lý và nguyên nhân khi lỗi.
- Giải quyết vấn đề gì:
  - Giúp người dùng không chuyên vẫn vận hành được ứng dụng nhanh và đúng cách.

---

## 2) 📦 Cài đặt

### 2.1 🍎 macOS
1. Kéo app vào thư mục `/Applications`.
2. Mở Terminal (`Command + Space` → gõ Terminal).
3. Chạy lệnh:

```bash
xattr -cr /Applications/Tiktok\ Video\ Cut\ Pro.app
```

### 2.2 Windows
1. Tải file `.exe`.
2. Mở trực tiếp để sử dụng.
3. Nếu bị cảnh báo, chọn `More info` → `Run anyway`.

---

## 3) Cách dùng nhanh

### 3.1 Dọn video (workflow chính)
1. Vào menu `Dọn video`.
2. Nhập KEY bản quyền.
3. Chọn `Video đầu vào`.
4. Chọn `Thư mục kết quả`.
5. Chỉnh `Độ nhạy`, nhập `Gemini API key`.
6. (Tuỳ chọn) chỉnh `Tiêu chí nhận diện`.
7. Bấm `Bắt đầu phân tích`.
8. Sang tab `Đoạn cắt`, bật/tắt từng đoạn theo nhu cầu.
9. Bấm `Xuất video`.

### 3.2 Bật filter khi xuất
1. Trong panel bên phải, bấm `Cài đặt xuất`.
2. Bật `Apply filter trước khi xuất`.
3. Chọn `Preset filter`.
4. Bấm `Xuất video`.

### 3.3 Ghép nhiều video
1. Vào menu `Xưởng ghép video`.
2. Chọn đủ 3 nguồn video.
3. Chọn mẫu ghép.
4. Chọn thư mục output.
5. Bấm `Bắt đầu xuất`.

### 3.4 Tạo preset filter mới
1. Vào menu `Phòng tạo bộ lọc`.
2. Chọn video test.
3. Chỉnh thông số theo nhu cầu.
4. Đặt tên preset và lưu.
5. Quay lại `Dọn video` hoặc `Xưởng ghép video` để dùng preset vừa lưu.

---

## 4) Tình huống thường gặp

- Không phân tích được:
  - Kiểm tra KEY bản quyền, API key, kết nối mạng.
- Không xuất được file:
  - Kiểm tra quyền ghi thư mục output.
- Kết quả cắt chưa như mong muốn:
  - Điều chỉnh độ nhạy, chỉnh tiêu chí nhận diện, bật/tắt thủ công từng đoạn.
- Ứng dụng báo timeout:
  - Chạy lại, kiểm tra mạng ổn định, thử video ngắn hơn nếu cần.

---

## 5) Liên hệ hỗ trợ

- Bản quyền thuộc về Shay Shay.
- Email liên hệ: `shay.hcmc.work@gmail.com`.
- Liên hệ để mua mã bản quyền.
