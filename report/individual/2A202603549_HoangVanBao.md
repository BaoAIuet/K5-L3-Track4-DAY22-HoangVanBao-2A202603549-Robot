# Báo cáo Day 22 · Nhánh Robot · Nhận thức 3D

**Họ tên** Hoàng Văn Bảo · **MSSV** 2A202603549 · **Ngày** 08/12/2026

Thí nghiệm chạy trên CPU. Lưới LiDAR và stereo dùng seed 0–4 để chọn cấu hình. Các kết quả đánh giá cấu hình đã chọn dùng seed 5–9. Các số đo trong bảng đã được làm tròn. [Kết quả tổng hợp](../../src/robot/results.json) · [Các lượt quét](../../src/robot/results/)

## 1. Depth và median scaling

| Căn chỉnh `noisy` | AbsRel | RMSE (m) | δ1 | Scale |
|---|---:|---:|---:|---:|
| `none` | 0,2000 | 1,1610 | 0,4993 | 1,0000 |
| `median` | 0,0419 | 0,2994 | 1,0000 | 1,2671 |

Tỉ số `median(gt) / median(pred)` hiệu chỉnh sai lệch theo hệ số toàn cục. Predictor `noisy` nhân độ sâu thật với 0,8 trước khi thêm nhiễu, nên hệ số 1,2671 gần với nghịch đảo 1,25. AbsRel giảm từ 20,00% xuống 4,19% sau khi bù hệ số. Phép chấm này dùng median của 69.870 pixel GT hợp lệ, trong khi robot cần một nguồn tham chiếu theo mét, chẳng hạn LiDAR đã hiệu chuẩn, để ước lượng hệ số khi chạy.

Sau khi căn scale và shift trong miền depth (`xyz_after_lsq`), sai số Euclid có median **0,1503 m** và p95 **0,6909 m**. Khoảng 95% điểm được chấm có sai số không quá 0,6909 m. Sai số XYZ bằng sai số độ sâu nhân độ dài tia qua pixel, nên cùng một sai số độ sâu có thể dịch điểm xa hơn ở rìa ảnh. Phép back-project rồi chiếu ngược bằng cùng nội tại cho sai số round-trip 0 m trên khung này. [Số đo depth](../../src/robot/results.json)

## 2. Mô hình tương đối và điểm thưa

| Căn chỉnh `relative` | AbsRel | δ1 |
|---|---:|---:|
| `none` | 0,7454 | 0,0000 |
| `median` | 0,1222 | 0,9434 |
| `lsq_depth` | 0,0786 | 0,9241 |
| `lsq_disparity` | 0,0397 | 1,0000 |

Predictor `relative` mô phỏng đầu ra dạng `a / Z + b`. `lsq_disparity` tìm `s` và `t` sao cho `s × pred + t` gần nhất với `1 / Z`, rồi lấy nghịch đảo để thu lại mét. Khi lấy nghịch đảo trước, số hạng `b` gây méo phi tuyến trong miền depth. Hệ số median chỉ bù được một phần sai lệch đó. `lsq_depth` giảm AbsRel so với median, nhưng δ1 giảm nhẹ vì hai chỉ số đo hai khía cạnh khác nhau. Với mô hình metric, nên báo số thô theo mét. Nếu cần hiệu chuẩn sai lệch scale hoặc offset giữa các miền, ước lượng trong miền depth trên dữ liệu hiệu chuẩn riêng rồi kiểm tra trên dữ liệu giữ lại.

| Điểm dùng để căn `relative` | % pixel ảnh | AbsRel | XYZ p95 (m) |
|---|---:|---:|---:|
| `gt_dense` | 90,98 | 0,0397 | 0,6929 |
| Mỗi 6 hàng | 7,54 | 0,0397 | 0,6933 |
| Mỗi 12 hàng | 3,76 | 0,0398 | 0,6946 |
| Mỗi 24 hàng | 1,88 | 0,0399 | 0,6944 |

Trong ba mức đã thử, **1,88%** là mức thấp nhất giữ mức tăng AbsRel trong 0,0010 và mức tăng XYZ p95 trong 0,0100 m so với căn bằng toàn bộ GT hợp lệ. Ở mức này, chênh lệch thực đo lần lượt khoảng 0,00013 và 0,0016 m. Các điểm neo mô phỏng lấy trực tiếp từ depth thật và phủ ảnh theo lưới đều. Với LiDAR thật, che khuất, lệch thời gian hoặc sai hiệu chuẩn có thể tạo cặp 2D–3D sai. Nếu các điểm neo chỉ tập trung trong một dải độ sâu hẹp, hệ số và độ lệch cũng khó ước lượng ổn định. [Quét mật độ điểm neo](../../src/robot/results/sparse_sweep.csv)

## 3. Ngưỡng mặt đường

Trung bình trên seed 0–4 với `eps = 0,4 m`. `object_points_lost` tính trên tất cả điểm ngoài mặt đường trong vùng chấm, gồm cả tường, cột và vật cản thấp.

| Threshold (m) | Ground recall | Điểm ngoài mặt đường bị loại | Điểm vật cản thấp bị loại |
|---:|---:|---:|---:|
| 0,10 | 0,9665 | 0,0270 | 0,2286 |
| 0,15 | 0,9883 | 0,0505 | 0,4390 |
| 0,20 | 0,9957 | 0,0759 | 0,5866 |
| 0,30 | 0,9999 | 0,1291 | 0,9798 |

Tăng ngưỡng làm dải inlier quanh mặt phẳng rộng hơn, thu được thêm điểm trên đoạn đường dốc hoặc cong nhưng cũng xóa thêm điểm của vật thấp. Khi tăng từ 0,10 m lên 0,15 m, ground recall chỉ tăng 2,17 điểm phần trăm trong khi tỉ lệ mất điểm vật thấp tăng 21,04 điểm phần trăm. Với mục tiêu giữ vật thấp, chọn **0,10 m** cho các thí nghiệm trong lưới này. Mức mất 22,86% trên tập tuning vẫn đáng kể và cần được đo lại trên địa hình thật. [Quét LiDAR](../../src/robot/results/sweep.csv)

## 4. DBSCAN và box

Trên seed 5–9, cấu hình mặc định sinh trung bình **38,2 box/khung** so với **9,2 box nhãn/khung**. Với ngưỡng ghép BEV IoU 0,30, có 37 TP, 154 FP và 9 FN. Tường, cột, phần mặt đường còn sót và vật cản thấp có thể sinh cụm, trong khi tập nhãn box chỉ gồm ô tô và người đi bộ. Ngoài ra, box thẳng trục (`yaw = 0`) ôm phần nhìn thấy của xe xoay có thể chồng lên box nhãn quá ít để được ghép.

DBSCAN có thể gộp hai vật nếu một chuỗi điểm lõi nối chúng trong bán kính `eps`. Cùng một vật có thể thành nhiều cụm nếu che khuất hoặc mật độ thấp tạo khoảng trống lớn hơn `eps`. Với bước góc LiDAR cố định, khoảng cách giữa các tia tăng theo cự ly. Có thể dùng `eps` nhỏ ở gần để giữ ranh giới và tăng dần theo cự ly để nối điểm thưa, với giới hạn trên để giảm gộp nhầm. [Kết quả LiDAR giữ lại](../../src/robot/results.json)

## 5. Stereo và ảnh thật

| Cảnh trên seed 5–9 | `numDisparities` | `blockSize` | Độ phủ | AbsRel | XYZ p95 (m) |
|---|---:|---:|---:|---:|---:|
| Có kết cấu | 32 | 7 | 0,8935 | 0,0428 | 0,6708 |
| Màu phẳng | 32 | 7 | 0,7721 | 0,2884 | 4,7306 |

Trong 12 cấu hình trên seed 0–4, cặp 32/7 có XYZ p95 thấp nhất (0,6845 m) trong nhóm đạt độ phủ ít nhất 80%. Với tiêu cự 207,85 px và baseline 0,12 m, tầm tìm kiếm 32 px tương ứng cận dưới danh nghĩa khoảng 0,78 m theo `Z = fB / d`. Ảnh màu phẳng cho nhiều vị trí có chi phí khớp tương tự dọc cùng hàng. Ước lượng disparity dễ sai hoặc bị loại, làm giảm đồng thời độ phủ và chất lượng phần còn chấm được. Vì `Z` tỉ lệ nghịch với `d`, sai số disparity nhỏ ở xa có thể tạo sai số depth lớn. [Quét SGBM](../../src/robot/results/stereo_sweep.csv) · [Kết quả giữ lại](../../src/robot/results.json)

| TUM · RMSE / XYZ p95 (m) | 1% điểm | 5% điểm | 10% điểm |
|---|---:|---:|---:|
| `nearest` | 0,1455 / 0,1416 | 0,0917 / 0,0537 | 0,0718 / 0,0329 |
| `linear` | 0,1268 / 0,2621 | 0,0811 / 0,1179 | 0,0639 / 0,0718 |

TUM gồm 8 khung RGB-D thật và chỉ chấm trên các pixel GT hợp lệ chưa được cấp làm điểm neo. `linear` có RMSE độ sâu thấp hơn ở cả ba mật độ, còn `nearest` có XYZ p95 thấp hơn. Kết quả phù hợp với việc nội suy tuyến tính giảm một số lỗi lớn mà RMSE phạt mạnh, đồng thời tạo thêm lỗi trung bình quanh biên khi trộn giá trị giữa vật và nền. `nearest` giữ biên sắc hơn, nhưng chọn nhầm điểm neo qua biên có thể gây lỗi độ sâu lớn. Với tránh vật cản, nên xem XYZ p95 và độ phủ trong vùng đường đi, đồng thời kiểm tra riêng các điểm ở biên và đuôi sai số vì p95 bỏ qua 5% điểm sai nhiều nhất. [Kết quả từng khung TUM](../../src/robot/results/tum.csv)

## 6. Đề xuất và rủi ro

| Thiết lập trên seed 5–9 | Threshold (m) | `eps` (m) | Precision | Recall | F1 | Điểm vật thấp bị loại |
|---|---:|---:|---:|---:|---:|---:|
| Mặc định | 0,15 | 0,6 | 0,1937 | 0,8043 | 0,3122 | 0,4547 |
| Ưu tiên giữ vật thấp | **0,10** | **0,4** | 0,1648 | 0,6304 | 0,2613 | **0,2734** |
| F1 cao nhất trên seed 0–4 | 0,30 | 0,8 | 0,4933 | 0,8043 | 0,6116 | 0,9237 |

Trên seed 0–4, lọc các cấu hình có ground recall từ 0,95 trở lên và mất tối đa 25% điểm vật thấp, sau đó chọn F1 cao nhất trong nhóm còn lại. Chỉ ngưỡng 0,10 m thỏa cả hai điều kiện. Tại ngưỡng này, `eps = 0,4 m` đạt F1 0,2308, cao hơn 0,1203 và 0,1385 của hai bán kính lớn hơn. Cấu hình F1 cao nhất toàn lưới đạt 0,5045 trên tuning nhưng loại 97,98% điểm vật thấp.

Trên tập giữ lại, cấu hình đề xuất giữ thêm 18,13 điểm phần trăm điểm vật thấp so với mặc định, đổi lại F1 giảm từ 0,3122 xuống 0,2613. Tỉ lệ mất 27,34% vượt tiêu chí tuning 25%. Trên đường thật có dốc chuyển tiếp hoặc gờ, một mặt phẳng RANSAC có thể để sót nhiều điểm đường hoặc xóa nhầm vật thấp. Cần kiểm tra theo từng loại địa hình và chiều cao vật trước khi dùng cấu hình này cho điều hướng. [Kết quả cấu hình đề xuất](../../src/robot/results/ground_choice.json)

## Bonus A · Depth Anything V2

| Predictor trên MuJoCo seed 0 | Căn chỉnh | AbsRel | RMSE (m) | δ1 |
|---|---|---:|---:|---:|
| Giả lập `relative` | `lsq_disparity` | 0,0397 | 0,2804 | 1,0000 |
| Depth Anything V2 Small (relative) | Nghịch đảo rồi chấm trực tiếp | 1,0694 | 13,0732 | 0,0416 |
| Depth Anything V2 Small (relative) | `lsq_disparity` | 0,0661 | 0,4379 | 0,9979 |
| Giả lập `noisy` | `none` | 0,2000 | 1,1610 | 0,4993 |
| Depth Anything V2 Metric Indoor Small | `none` | 0,2489 | 1,0621 | 0,4346 |
| Depth Anything V2 Metric Indoor Small | `lsq_depth` | 0,1394 | 0,6602 | 0,8833 |

Bản relative cần cả scale lẫn shift trong miền disparity để chuyển sang mét. Căn đầy đủ làm AbsRel giảm còn 0,0661 và XYZ p95 đạt 0,9946 m. Bản Metric Indoor cho depth theo mét ngay từ đầu. Trên khung này, `lsq_depth` tìm hệ số 1,0012 và độ lệch −0,8388 m, giảm RMSE còn 0,6602 m. Hai lượt LSQ dùng GT dày của chính khung nên thể hiện hiệu quả sau căn với tham chiếu đầy đủ. Predictor giả lập sinh trực tiếp từ GT, còn hai checkpoint nhận ảnh màu phẳng có ít kết cấu hơn ảnh thật. Số đo MuJoCo minh họa ảnh hưởng của cách căn trên khung render này. [Kết quả relative](../../src/robot/results/depth_hf.json) · [Kết quả Metric Indoor](../../src/robot/results/depth_hf_metric.json)

| TUM · RMSE / XYZ p95 (m) | 1% điểm | 5% điểm | 10% điểm |
|---|---:|---:|---:|
| Depth Anything V2 relative căn bằng điểm thưa | 0,1328 / 0,2806 | 0,1336 / 0,2826 | 0,1346 / 0,2868 |

Trên 8 khung TUM, bản relative chỉ dùng 1%, 5% hoặc 10% điểm GT hợp lệ để khớp scale và shift cho từng ảnh. Ở 1%, RMSE 0,1328 m nằm giữa `nearest` (0,1455 m) và `linear` (0,1268 m), còn XYZ p95 cao hơn cả hai. Khi tăng mật độ, hai cách nội suy ở Câu 5 tận dụng thêm điểm gần vị trí cần đo và cải thiện rõ, trong khi AbsRel của mô hình giữ quanh 0,0399. Hai tham số căn toàn ảnh chỉ hiệu chỉnh quan hệ disparity chung nên lỗi hình dạng cục bộ vẫn còn. Tập pixel được chấm cũng đổi theo mật độ vì luôn loại các điểm đã dùng để căn. [Kết quả TUM theo mật độ](../../src/robot/results/tum_hf.json) · [Số đo từng khung](../../src/robot/results/tum_hf.csv)

## Dùng AI

AI hỗ trợ triển khai chín TODO, chạy kiểm thử và thí nghiệm, đối chiếu tệp kết quả và soạn báo cáo.
