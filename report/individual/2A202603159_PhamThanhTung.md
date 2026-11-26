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
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_159/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_159/frames_B.txt --config d14_159/best_config.json --gt d14_159/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
