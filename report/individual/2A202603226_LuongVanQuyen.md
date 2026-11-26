# Báo cáo Day 14 — Lương Văn Quyền — 2A202603226

- Mã học viên dùng với `--student`: `226`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- **Dự đoán của học viên:** Tôi muốn giảm ngưỡng độ tin cậy (confidence threshold) vì dự đoán số hộp phải thêm thủ công do bỏ sót xe sẽ giảm.
- **Cơ sở từ ảnh BEV tập A:** Ở `s04f09`, dự đoán gốc chỉ có một hộp `Car` nhỏ chiếu vào một phần xe buýt xanh sau lan can trong `cam05` và `cam06`. Tôi muốn kiểm tra xem ngưỡng thấp hơn có giữ thêm được ứng viên ở các vùng xe bị che khuất hay không.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`:
- Kết quả leave-one-out:
- Nhận xét về độ ổn định trên từng frame và lý do chọn cấu hình:

## 3. Trước/sau (bước 8)

- Ảnh so sánh:
- Thay đổi chi phí sửa trên tập A:
- Đối chiếu dự đoán ở mục 1 bằng số hộp xóa, thêm và sửa:

## 4. Tập B

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại hộp tốn công sửa nhất ở tập B:

## 5. Giới hạn

- Tập A chỉ có 3 frame. Cấu hình có chi phí thấp trên A có thể cho kết quả khác trên các cảnh còn lại.
- PointPillars dùng trọng số KITTI với ba lớp gốc. Trong pipeline VF, Truck và Bus được suy ra từ kích thước hộp Car, nên cần đối chiếu với ảnh camera và point cloud.
- Chi phí sửa là điểm có trọng số theo số thao tác xóa, thêm và sửa hộp. Bài đo này chưa ghi thời gian thao tác thực tế trên CVAT.
