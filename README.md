# PoseMate AI V2.0
Deploy all files to GitHub Pages (main / root), or run `python -m http.server 8000` and open http://localhost:8000 on the same computer. Phone access requires HTTPS. Grant camera permission. AI loads MediaPipe 0.10.21 and public model assets from CDN/Google Storage; internet required for AI startup. No API key. Photos processed locally.

9 built-in schematic poses, including 2 couple poses. Favorites persist locally for built-ins only. Upload an image to extract landmarks and silhouette using selfie segmentation; fallback is whole-image edge detection. Built-in outlines are schematic, not photographic silhouettes. Score is a heuristic screen-space landmark distance (not a calibrated AI probability), requires at least 10 visible joints per person. Arrows show largest deviations; couple matching is by horizontal order. Auto capture requires stable score for 1.2 seconds, cancels countdown if score drops, rearms after mismatch. Manual capture works without AI. Vietnamese speech depends on browser voices. Captures omit overlays. PWA caches local app shell only, not external models. No real-device/browser integration testing performed; CDN availability and model compatibility not verified in this environment.

## V3.0
Thay toàn bộ file trên GitHub Pages. HTTPS/localhost bắt buộc cho camera. Thêm nhận diện cảnh gián tiếp bằng nhãn ImageNet, gợi ý căn khung, burst 5 ảnh xếp theo độ nét/ánh sáng, phát hiện dấu hiệu nhắm mắt, bộ sưu tập IndexedDB, nhóm 3–10 người, so sánh ảnh mẫu và nét hậu cảnh, cache tài nguyên AI. Các mẫu nhóm là sơ đồ, không phải ảnh thực. Chưa có thư viện 100 ảnh thật, ước lượng góc máy 3D hoặc hướng nhìn chính xác. Offline phụ thuộc cache, dung lượng và trình duyệt. Chưa kiểm thử camera hoặc tải mô hình thực tế. Dữ liệu cá nhân lưu cục bộ; xóa dữ liệu trình duyệt sẽ mất mẫu.

## V3.1
120 biến thể sơ đồ tạo dáng (6 kiểu tay × 5 kiểu chân × 4 biến thể), cộng 17 mẫu cũ. Tìm kiếm, lọc số người, phân trang 18 mẫu. Không phải 120 ảnh thật hoặc 120 tư thế độc lập. Giữ IndexedDB cũ. Chưa có thanh toán, tài khoản hoặc kiểm thử thiết bị.

## V3.3 – Stability & Premium UI
- 5 tab, camera tắt khi rời tab hoặc ẩn trang; phải bật lại thủ công.
- 3 chế độ tốc độ AI; phân tích mắt mặc định tắt. Giữ IndexedDB và khóa yêu thích cũ.
- Kiểm tra kích thước ảnh 20 MB; kiểm tra tọa độ hữu hạn và điểm phạt RMS.
- Chạy `node tests/pose-test.mjs` để kiểm tra 7 điều kiện toán học.
- Chưa kiểm thử camera, CDN, offline hoặc giao diện trên thiết bị thật. Không có thanh toán, tài khoản hoặc ảnh mẫu thương mại. Không thay thế kiểm thử Android/iOS trước phát hành.

## V3.3 – Intelligent Photographer
- Smart Overlay: tùy chọn khung xương một người, điều chỉnh chiều dài chi theo khớp nhìn thấy, giới hạn 70–130%; không biến dạng ảnh đường viền. Điểm vẫn dựa trên tọa độ 2D.
- Lighting: đo độ sáng khung hình mỗi giây; không xác định chính xác ngược sáng trên mặt.
- Camera Director: nút cấp quyền cảm biến, độ nghiêng ngang ước tính; không đo góc máy 3D.
- Solo: bật camera, chọn mẫu, nhấn Solo; tự chụp một ảnh theo ngưỡng. Flow: năm mẫu một người đầu tiên, tự chuyển sau khi chụp; tải từng ảnh trong danh sách. Dừng khi rời camera. Ảnh chuỗi chỉ tồn tại trong phiên.
- Không có ảnh mẫu thương mại mới. Không thay đổi IndexedDB.
- Kiểm thử: node tests/pose-test.mjs và node tests/intelligent-test.mjs. Chưa chạy camera, cảm biến, MediaPipe hay giao diện trên thiết bị thật.

## V3.4
See RELEASE_V34.md for implemented scope, limitations and beta checklist; CONTENT_REGISTER.csv is a 200-slot rights tracking plan, not a photo library.
