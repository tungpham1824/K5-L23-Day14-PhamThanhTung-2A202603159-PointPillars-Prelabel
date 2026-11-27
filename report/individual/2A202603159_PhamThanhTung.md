# Báo cáo Day 14 — Phạm Thanh Tùng — 2A202603159

- Mã học viên dùng với `--student`: `159`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Kết quả cấu hình gốc (`score_thr=0.1`, `min_points=0`) trên tập A:

| Frame | Dự đoán | GT | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| s02f35 | 32 | 10 | 22 | 0 | 2 | 7.6 |
| s04f54 | 20 | 12 | 8 | 0 | 1 | 2.9 |
| s05f14 | 24 | 17 | 7 | 1 | 0 | 3.1 |
| **Tổng** | **76** | **40** | **37** | **1** | **3** | **13.6** |

- Tham số tôi nghĩ giảm công sửa nhiều nhất: **`score_thr`** (tăng từ 0.1 lên khoảng 0.3–0.4), kết hợp **`min_points`** (tăng từ 0 lên khoảng 5).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa chiếm đa số. Trên 3 frame, model dự đoán 76 hộp nhưng chỉ có 40 vật thể thật (GT), tức 37 hộp cần xóa (49%) trong khi chỉ sót 1 vật thể. Chi phí xóa là 37 × 0.3 = 11.1, chiếm 82% tổng chi phí 13.6. Nhìn ảnh BEV, nhiều hộp đỏ nhỏ nằm rải rác ở rìa vòng 50 m, trùng vị trí cây cối, lan can cầu và cột đèn — đây là các vật thể không phải phương tiện nhưng tạo cụm điểm LiDAR khiến model nhận nhầm thành Car. Ở frame s02f35, 22/32 hộp là thừa (69%), nhiều hộp bám dọc hàng rào và thân cây hai bên đường. Tăng `score_thr` lên 0.3–0.4 sẽ loại bớt các hộp có độ tin cậy thấp (thường là nhiễu trên cây cối, cột), giảm đáng kể số hộp phải xóa tay. Thêm `min_points=5` sẽ loại các hộp bao quanh quá ít điểm LiDAR (thường là vật thể xa hoặc cột nhỏ). Rủi ro khi tăng ngưỡng: có thể sót thêm vài vật thể thật ở xa (chi phí thêm 1.0/hộp), nhưng vì tỷ lệ box thừa áp đảo (37 xóa vs 1 thêm), lợi ích giảm xóa sẽ lớn hơn rủi ro sót thêm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 37 | 1 | 3 | 13.6 |
| `best_config.json` | 21 | 5 | 0 | 11.3 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ `0.1` lên `0.4` (`min_points` giữ nguyên `0`; thực tế `min_points=0, 5, 10` ở mức `score_thr=0.4` đều cho cùng chi phí `11.3`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  s02f35: cấu hình chọn {'score_thr': '0.2', 'min_points': '5'} → 6.1 (tốt nhất có thể 4.2)
  s04f54: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.3 (tốt nhất có thể 1.9)
  s05f14: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 3.8 (tốt nhất có thể 3.1)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình **không hoàn toàn ổn định** trên từng frame vì tập tune chỉ có 3 frame nên cấu hình tối ưu biến động theo từng cảnh (`0.2` cho `s02f35`, `0.5` cho `s04f54`, `0.4` cho `s05f14`), và trên `s05f14` chi phí khi dùng `score_thr=0.4` còn tăng nhẹ từ `3.1` lên `3.8`. Dù vậy, tôi vẫn chọn `best_config.json` (`score_thr=0.4`) để áp dụng cho tập B vì nó đạt tổng chi phí thấp nhất trên cả 3 frame (`11.3` so với `13.6`), không bị quá gắt như `0.5` (làm sót tới 9 vật thể), và giúp lọc bớt gần một nửa số box nhiễu mà không cần đánh đổi quá nhiều.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_159/compare/s02f35.jpg)

- `scripts/pp_compare.py` báo **giảm 17%** công sửa trên tập A (`13.6 → 11.3`; cụ thể `s02f35`: `7.6 → 5.6`, `s04f54`: `2.9 → 1.9`, `s05f14`: `3.1 → 3.8`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 **đúng về xu hướng chính** khi nhận định tăng `score_thr` lên khoảng `0.3–0.4` sẽ giảm công sửa nhiều nhất nhờ cắt giảm box thừa: số hộp cần `xóa` giảm mạnh từ `37` xuống `21` (bớt `16` hộp nhiễu trên cây cối, lan can, cột). Tuy nhiên, `min_points=5` không có tác dụng bổ sung tại ngưỡng `score_thr=0.4` (chi phí vẫn là `11.3`), và đúng như rủi ro đã nêu ở mục 1, nâng ngưỡng điểm khiến số vật thể bị sót (`thêm`) tăng từ `1` lên `5` (cộng thêm `4.0` chi phí, trong khi `sửa` giảm từ `3` xuống `0`). Vì chi phí `thêm` (`1.0`) cao gấp hơn 3 lần chi phí `xóa` (`0.3`), mức giảm tổng chi phí dừng ở `17%` thay vì giảm sâu hơn.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_159/frames_B.txt --config d14_159/best_config.json --gt d14_159/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 99 | 21 | 8 | 54.7 |

*(Tổng trên 12 frame: GT `169`, dự đoán `247`, khớp `148`)*

- Loại box tốn công sửa nhất ở tập B:
  - **Theo tổng đóng góp chi phí:** Box thừa (`xóa`) chiếm tỷ trọng cao nhất (`99 × 0.3 = 29.7`, tương đương `54.3%` tổng chi phí `54.7`), tập trung nhiều ở các frame có cây cối/dải phân cách hoặc nhiều box `Cyclist` giả như `s01f45` (`xóa 22`), `s05f30` (`xóa 15`), `s03f31` (`xóa 12`), `s04f07` (`xóa 12`).
  - **Theo công thao tác trên từng hộp:** Vật thể bị sót (`thêm 21` hộp, đóng góp `21.0` điểm chi phí — `38.4%`) tốn thời gian nhất khi sửa tay trên CVAT vì phải tạo mới bằng `Shape` và căn đủ 3 khung chiếu, xảy ra nhiều nhất ở `s01f01` (`thêm 7`), `s04f22` (`thêm 4`), `s05f45` (`thêm 3`). Ngoài ra có `8` hộp cần `sửa` (`4.0` điểm chi phí) do lệch vị trí/kích thước/góc hoặc sai lớp.

## 5. Giới hạn

- **Tập tune quá nhỏ (chỉ 3 frame):** Kết quả `leave-one-out` cho thấy cấu hình tốt nhất thay đổi theo từng frame (`0.2` cho `s02f35`, `0.5` cho `s04f54`, `0.4` cho `s05f14`). Việc tối ưu `score_thr=0.4` dựa trên 3 frame dễ bị quá khớp (overfit) vào đặc điểm của tập A; khi áp dụng sang 12 frame tập B vẫn phát sinh `99` box thừa và `21` box bị sót.
- **Khác biệt miền dữ liệu (domain gap) KITTI ↔ VF:** Model PointPillars được huấn luyện trên KITTI (LiDAR 64 tia, chỉ nhìn 90° phía trước, chỉ có 3 lớp `Car`, `Pedestrian`, `Cyclist`). Khi chạy 4 lượt xoay (`passes=4`) trên VF 360°, model không trực tiếp nhận diện `Truck`/`Bus` (phải đổi nhãn từ `Car` theo ngưỡng kích thước nên dễ tách đôi hoặc sai lớp), đồng thời hay nhận nhầm tán cây/lan can thành `Cyclist` hoặc `Car` (như `s01f45` dự đoán tới `15` `Cyclist`).
- **Công thức chi phí chỉ là xấp xỉ:** Hàm `0.3·xóa + 1.0·thêm + 0.5·sửa` trong bán kính `50 m` với ngưỡng `BEV IoU >= 0.3` chưa phản ánh chính xác thời gian sửa thực tế trên CVAT (ví dụ: vẽ mới một người đi bộ ở xa hay sửa cuboid bị tách đôi tốn nhiều thao tác chuột hơn hẳn mức chênh hệ số cố định).
