# Trạng thái tích hợp (Integration Status)

- **Gói dữ liệu (`src/vmap/data/`)**: Đã có đầy đủ các module thu thập, chuẩn hóa, lưu trữ và truy vấn dữ liệu (không còn thiếu như ghi nhận cũ).
- **Dữ liệu thực tế (`live`)**: Đã thu thập 4 phiên (25–30/11/2026) vào `data/vmap_live.db` (ghi nhận 27 lần ngắt kết nối); có bản rút gọn mẫu tại `data_sample/vmap_sample.db`.
- **Ngưỡng hiệu chỉnh cảnh báo**: Đã hạ `min_train_sessions` từ 3 xuống 2 (huấn luyện 2 phiên, đánh giá cảnh báo trên 2 phiên tiếp theo).
