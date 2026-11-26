# Báo cáo Day 14 — Lương Văn Quyền — 2A202603226

- Mã học viên dùng với `--student`: `226`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- **Dự đoán của học viên:** Tôi muốn giảm ngưỡng độ tin cậy (confidence threshold) vì dự đoán số hộp phải thêm thủ công do bỏ sót xe sẽ giảm.
- **Cơ sở từ ảnh BEV tập A:** Ở `s04f09`, dự đoán gốc chỉ có một hộp `Car` nhỏ chiếu vào một phần xe buýt xanh sau lan can trong `cam05` và `cam06`. Tôi muốn kiểm tra xem ngưỡng thấp hơn có giữ thêm được ứng viên ở các vùng xe bị che khuất hay không.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 8 | 1 | 0 | 3,40 |
| `best_config.json` | 8 | 1 | 0 | 3,40 |

- Cấu hình được chọn giữ `score_thr=0.1` và `min_points=0`, đúng với cấu hình gốc. Bốn tổ hợp `score_thr ∈ {0.1, 0.2}`, `min_points ∈ {0, 5}` đồng hạng ở chi phí 3,40.
- Leave-one-out chọn `score_thr=0.1`, `min_points=0` trong cả ba lượt. Chi phí trên frame giữ lại lần lượt là 0,60 (`s02f12`), 1,60 (`s04f09`) và 1,20 (`s05f28`), bằng mức thấp nhất trong lưới của từng frame.
- Cấu hình được chọn nhất quán trong ba lượt leave-one-out, với chi phí thấp nhất trong lưới ở cả ba frame giữ lại. Các cấu hình đồng hạng có cùng số hộp cần xóa, thêm và sửa.
- Hỗ trợ trên tập A: trợ lý AI đã xóa 8 hộp và thêm 1 hộp `Bus` trong lượt kiểm tra ban đầu. Bản xuất CVAT dùng cho sweep trùng với bản xuất sau lượt hỗ trợ đó.

## 3. Trước/sau (bước 8)

![Ảnh so sánh trước và sau sweep ở s04f09](../../d14_226/compare/s04f09.jpg)

- Chi phí sửa trên tập A là 3,40 ở cả hai cấu hình, thay đổi 0%.

Kết quả sweep trên tập A khi giữ `min_points=0`.

| `score_thr` | Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|---:|
| 0,4 | 2 | 12 | 0 | 12,60 |
| 0,1 | 8 | 1 | 0 | 3,40 |

**Đối chiếu dự đoán 5b** : Hạ `score_thr` từ 0,4 xuống 0,1 làm số hộp cần thêm giảm **12 → 1**, nhưng số hộp cần xóa tăng **2 → 8**: giảm bỏ sót nhưng tăng hộp dư. Chi phí giảm **12,60 → 3,40** trong sweep, nhưng vẫn bằng cấu hình gốc nên thay đổi so với gốc là **0%**.

## 4. Tập B

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 17 | 3 | 0 | 8,10 |

- Lớp `Car` chiếm phần lớn chi phí, với 16 hộp phải xóa (4,80 điểm). Ba hộp cần thêm là hai `Bus` (`s01f20`, `s02f03`) và một `Cyclist` (`s04f19`).
- Hỗ trợ trên tập B: trợ lý AI đã so ảnh camera với LiDAR, xóa 17 hộp và thêm 3 hộp trên CVAT. Bản xuất có 327 cuboid trên 12 frame. Hộp `Pedestrian` `pp_id=40` ở `s01f35` cần xác nhận vị trí trong point cloud.

## 5. Giới hạn

- Tập A chỉ có 3 frame. Cấu hình có chi phí thấp trên A có thể cho kết quả khác trên các cảnh còn lại.
- PointPillars dùng trọng số KITTI với ba lớp gốc. Trong pipeline VF, Truck và Bus được suy ra từ kích thước hộp Car, nên cần đối chiếu với ảnh camera và point cloud.
- Chi phí sửa là điểm có trọng số theo số thao tác xóa, thêm và sửa hộp. Bài đo này chưa ghi thời gian thao tác thực tế trên CVAT.
