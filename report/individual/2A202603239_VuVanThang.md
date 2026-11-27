# Báo cáo Day 14 — Vũ Văn Thắng — 2A202603239

- Mã học viên dùng với `--student`: `2A202603239`
- `seed_tag` trong `frames_A.txt`: `d2c691df78`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ mức gốc `0.1` lên khoảng `0.3`–`0.4`, kết hợp thêm lọc `min_points` ở mức vừa phải như `5`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát 3 ảnh BEV và camera trong `d14_2A202603239/png_A/` (`s01f17`, `s04f56`, `s05f22`) cùng số đo gốc ở bước 5 (`GT 36`, dự đoán `84`, khớp `30`, `xóa 54`, `thêm 6`, `sửa 2`, tổng chi phí `23.2`), vấn đề lớn nhất là **box thừa (false positive) rất nhiều**: phần chi phí xóa (`0.3 × 54 = 16.2`) chiếm gần 70% tổng chi phí gốc. Trên cả 3 frame đều xuất hiện nhiều hộp điểm tin cậy thấp (`0.17`–`0.45`) đặt nhầm vào dải cây/bụi rậm giữa đường, lan can vàng (`s04f56`), biển báo trên cao hoặc ngay trên nắp ca-pô xe thu thập dữ liệu (`dist < 2 m`). Trong khi đó, đa số xe con/xe máy thật gần và rõ đều có `score` cao hơn (`>= 0.5`), còn `6` vật bị sót chủ yếu là lớp lớn không có trong KITTI (`Bus`, `Truck`) hoặc vật ở xa/bị che. Vì vậy, tăng `score_thr` lên vùng `0.3`–`0.4` (và lọc nhẹ `min_points`) được dự đoán sẽ cắt mạnh số hộp phải xóa để giảm tổng chi phí, nhưng không nên tăng quá cao lên `0.5` hoặc `min_points=10` vì mỗi hộp thật bị rơi mất sẽ phạt `1.0` điểm (gấp 3,33 lần chi phí xóa một hộp thừa).

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603239/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603239/frames_B.txt --config d14_2A202603239/best_config.json --gt d14_2A202603239/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- ...
