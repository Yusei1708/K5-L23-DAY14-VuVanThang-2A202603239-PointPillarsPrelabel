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
| Gốc | 54 | 6 | 2 | 23.2 |
| `best_config.json` | 18 | 7 | 2 | 13.4 |

- Tham số đã đổi trong `best_config.json`: chỉ đổi `score_thr: 0.1 -> 0.4` (`min_points` giữ nguyên `0` vì tại `score_thr = 0.4`, cả ba mức `min_points = 0, 5, 10` đều cho cùng kết quả `xóa 18, thêm 7, sửa 2 → chi phí 13.40`, và script giữ cấu hình tối giản nhất).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

```text
Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
  s01f17: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 5.4 (tốt nhất có thể 5.0)
  s04f56: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 2.5 (tốt nhất có thể 2.5)
  s05f22: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 5.5 (tốt nhất có thể 5.5)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Có, cấu hình `{'score_thr': 0.4, 'min_points': 0}` rất ổn định trên cả 3 lượt leave-one-out: cả 3 lần bỏ ra 1 frame đều chọn đúng cùng 1 cấu hình này; trên `s04f56` (`2.5/2.5`) và `s05f22` (`5.5/5.5`) đạt đúng mức tối ưu có thể, còn trên `s01f17` đạt `5.4` (chỉ kém mức tốt nhất có thể `5.0` đúng `0.4` điểm). Trong khi đó, giữ ngưỡng thấp (`score_thr = 0.3`) vẫn để sót quá nhiều hộp thừa (`chi phí 17.50`, `xóa 35`), còn nâng tiếp lên `score_thr = 0.5` làm mất thêm 3 vật thật (`thêm 7 -> 10`) khiến tổng chi phí tăng ngược lên `14.30`. Vì vậy tôi chọn `best_config.json` (`score_thr = 0.4`, `min_points = 0`) cho tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603239/compare/s04f56.jpg)

- `scripts/pp_compare.py` báo giảm **42%** công sửa trên tập A (`23.2 -> 13.4`; từng frame: `s01f17: 7.4 -> 5.4`, `s04f56: 5.8 -> 2.5`, `s05f22: 10.0 -> 5.5`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 **đúng ở ý chính** (`score_thr` là tham số quyết định, vùng tối ưu quanh `0.4` và tăng lên `0.5` sẽ bị phản tác dụng), nhưng **lệch một phần ở `min_points`**:
  - Về `score_thr`: đúng như dự đoán, nâng từ `0.1` lên `0.4` cắt giảm được `36` hộp thừa (`xóa 54 -> 18`, giảm `10.8` điểm chi phí xóa) trong khi chỉ làm rơi thêm đúng `1` hộp thật (`thêm 6 -> 7`, tăng `1.0` điểm) và giữ nguyên `sửa = 2`, đưa tổng chi phí từ `23.2` xuống `13.4` (như ảnh `s04f56.jpg`, số hộp thừa giảm mạnh từ `xóa 11` xuống `xóa 0`). Đúng như cảnh báo ở mục 1, tăng tiếp lên `score_thr = 0.5` chỉ bớt thêm `7` hộp xóa (`18 -> 11`) nhưng làm rơi thêm `3` hộp thật (`thêm 7 -> 10`), khiến chi phí xấu đi thành `14.3`.
  - Về `min_points`: ở ngưỡng gốc `score_thr = 0.1` hoặc `0.2`, `min_points = 5` có giúp giảm nhẹ chi phí (`23.2 -> 22.6` và `21.4 -> 20.8`), nhưng khi đã nâng `score_thr = 0.4`, hầu hết các hộp ít điểm đã bị loại bởi ngưỡng điểm tin cậy nên `min_points = 5` và `10` không làm thay đổi thêm số hộp (`cùng 13.40`).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603239/frames_B.txt --config d14_2A202603239/best_config.json --gt d14_2A202603239/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 120 | 25 | 6 | 64.0 |

*(Tổng 12 frame tập B: `GT 134`, `dự đoán 229`, `khớp 109`, `xóa 120`, `thêm 25`, `sửa 6` → `0.3×120 + 1.0×25 + 0.5×6 = 64.0`.)*

- Loại box tốn công sửa nhất ở tập B:
  1. **Xóa box thừa (`120` hộp = `36.0` điểm, chiếm 56,3% tổng chi phí):** chủ yếu là `Car` (`81` hộp) và `Cyclist` (`35` hộp), thêm `4` `Pedestrian`. Dù đã tăng `score_thr = 0.4`, model vẫn tạo nhiều hộp thừa có `score >= 0.4` trên dải cây/bụi lá đỏ ở giải phân cách và vỉa hè (nặng nhất ở `s05f01` xóa 20, `s03f51` xóa 18, `s02f52` và `s03f34` mỗi frame xóa 12), nhà chờ xe buýt/biển quảng cáo (`s02f27`, `s05f31`), biển báo trên cao lơ lửng (`s02f11`, `s02f52`), và phần nắp ca-pô của xe ego (`dist < 2 m`).
  2. **Thêm box bị sót (`25` hộp = `25.0` điểm, chiếm 39,1% tổng chi phí):**
     - **Xe cỡ lớn (`Bus` 4/4 sót hoàn toàn, `Truck` 3/6 sót hoàn toàn và 3/6 bị gắn nhầm `Car` cần sửa):** tổng cộng nhóm `Bus`/`Truck` tốn `7.0` điểm thêm + `1.5` điểm sửa (`8.5` điểm) vì model KITTI không có hai lớp này (ví dụ xe buýt ở `s01f03`, `s01f53`, `s02f11`, `s03f51`; xe tải thùng/tải nhẹ ở `s01f29`, `s03f04`, `s05f48`; xe tải nặng màu xanh ở `s05f01` chỉ nhận mỗi cabin thành `Car`).
     - **`Cyclist` (`6` hộp thêm) và `Pedestrian` (`6` hộp thêm, tốn `12.0` điểm):** người đi bộ/đi xe đạp ở vỉa hè, ngã tư hoặc bị che khuất thường có ít điểm LiDAR nên bị tụt dưới ngưỡng `0.4`, hoặc bị dự đoán nhầm thành hộp `Car` quá lớn làm lệch IoU `< 0.3` (như người đi xe đạp ở `s01f53` và `s03f51`).
     - **`Car` (`6` hộp thêm, tốn `6.0` điểm):** đáng chú ý nhất là xe van Iveco xanh cỡ lớn ngay sát ego ở `s05f48` (`dist ≈ 4.5 m`, >9.600 điểm) bị bỏ sót hoàn toàn do hình dáng hộp khác phân bố xe con KITTI, cùng một số xe bị che khuất/ngưỡng thấp ở `s01f03`, `s01f53`, `s02f27`, `s03f04`.
  3. **Sửa box đã khớp (`6` hộp = `3.0` điểm, chiếm 4,7% tổng chi phí):** gồm `3` xe `Truck` đổi lớp/kích thước từ `Car` (`s01f03`, `s03f04`, `s05f01`), `2` `Car` chỉnh chiều dài/đáy ở `s02f11`, và `1` `Pedestrian` thu gọn chiều dài ở `s01f53`.

## 5. Giới hạn

- **Tập tune rất nhỏ (chỉ 3 frame tập A):** tune `score_thr` chỉ trên 3 frame (`s01f17`, `s04f56`, `s05f22`) dễ bị phụ thuộc vào bối cảnh của 3 frame đó. Sang 12 frame tập B có nhiều tuyến đường phủ dày bụi cây lá đỏ ven giải phân cách (`s05f01`, `s03f51`, `s03f34`, `s05f48`), ngưỡng `score_thr = 0.4` vẫn để lọt `120` hộp thừa (trung bình `10` hộp xóa/frame, cao hơn mức `6` hộp xóa/frame trên tập A).
- **Khoảng cách miền dữ liệu và thiếu lớp của model KITTI:** PointPillars pre-trained học trên LiDAR 64 tia của KITTI (chỉ 3 lớp `Car`, `Pedestrian`, `Cyclist`, góc nhìn phía trước), còn VF dùng LiDAR 40 tia 360° với mật độ điểm thưa hơn và cần đủ 5 lớp. Hệ quả là model không có `Truck`/`Bus` (luật hậu xử lý theo kích thước không bắt được xe tải/buýt khi bản thân model đã bỏ sót hoặc chỉ bắt phần cabin), nhận nhầm bụi cây/rào chắn có hình khối tương tự xe, và bỏ sót cả xe van cỡ lớn ngay gần cảm biến (`s05f48`).
- **Công thức chi phí là chỉ số ước lượng, không phải thời gian làm việc thực của người gán nhãn:** trọng số `0.3·xóa + 1.0·thêm + 0.5·sửa` chỉ phản ánh mức độ tương đối giữa các loại lỗi hộp; ngoài đời thực, vẽ mới một xe buýt/xe tải bị che khuất hay căn lại góc quay (`flip yaw`) tốn công khác hẳn vẽ một hộp gần rõ ràng, nên mức giảm `42%` trên tập A **không** đồng nghĩa với "giảm 42% thời gian" hay "tiết kiệm X giờ công" và cũng chỉ đo trên chính 3 frame đã dùng để chọn tham số.
- **Một vài trường hợp biên 50 m và vật bị che khuất:** các xe ở rìa ngưỡng `50 m` (như xe buýt/xe con có tâm thực tế `> 50 m` ở `s01f03`, `s02f11`, `s03f51`) hoặc xe phía sau dải cây cao có mật độ điểm rất thưa, việc xác định kích thước chính xác vẫn phụ thuộc nhiều vào đối chiếu ảnh camera và có sai số suy luận nhất định.
