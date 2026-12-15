# PoseMate V1.0
MVP camera và mẫu khung xương, 4 mẫu đứng, tạo nét biên ảnh cá nhân (không tách nền), kéo/thu phóng/lật, lưới, chụp JPEG. Chưa có MediaPipe hay chấm điểm AI.
## Triển khai
Tạo repository GitHub public, upload toàn bộ file trong thư mục này vào root, Settings > Pages > Deploy from a branch > main / root > Save. Mở URL HTTPS được GitHub cung cấp trên điện thoại, cấp quyền camera. Có thể thêm vào màn hình chính qua menu trình duyệt nếu hỗ trợ.
## Chạy local
python -m http.server 8000 rồi mở http://localhost:8000 trên chính máy chạy server. HTTP qua IP LAN thường không có quyền camera.
## Kiểm thử thủ công
Bật camera, đổi camera, chọn từng mẫu, kéo, lật, đổi kích thước, tải ảnh, chụp và tải JPEG; kiểm tra ảnh không có overlay. Kiểm tra quyền bị từ chối. Chưa kiểm thử camera trên thiết bị thật.
