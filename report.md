# Báo cáo Day 17

Các lượt phân loại dùng 20.000 ảnh train (`n_train=20000`) và chạy trên CPU.

## 1. MLP và CNN

| Model | Tham số | val_acc qua 3 seed (%) |
|---|---:|---:|
| raw_mlp | 50,890 | 92.50 ± 0.93 |
| cnn w8-flatten | 9,098 | 97.17 ± 0.19 |

MLP duỗi ảnh thành một vector rồi xử lý bằng các lớp kết nối đầy đủ. CNN dùng cùng một kernel ở nhiều vị trí để phát hiện cùng một đặc trưng cục bộ. Việc chia sẻ trọng số góp phần giúp CNN gốc dùng ít tham số hơn MLP khoảng 5,6 lần và đạt `val_acc` cao hơn trong thí nghiệm này.

## 2. Xáo pixel ở seed 0

| Model | val_acc ảnh gốc | val_acc ảnh xáo | Chênh lệch (điểm phần trăm) |
|---|---:|---:|---:|
| raw_mlp | 91.56% | 92.80% | +1.24 |
| cnn | 97.38% | 92.24% | −5.14 |

Cùng một hoán vị được áp dụng cho train, validation và test. Phép xáo phá vỡ quan hệ lân cận mà các kernel CNN khai thác, khiến độ chính xác của CNN giảm. MLP kết nối với toàn bộ vector đầu vào nên ít phụ thuộc trực tiếp vào quan hệ lân cận. Mức tăng 1,24 điểm phần trăm của MLP được quan sát ở seed 0 và cần thêm lượt chạy để đánh giá độ ổn định.

## 3. Thử nghiệm ở seed 0

| Model | Config | val_acc (%) | val_shift4 (%) | params | p95_ms | train_s |
|---|---|---:|---:|---:|---:|---:|
| `cnn` | `w8-flatten` | 97.38 | 49.10 | 9,098 | 0.158 | 6.0 |
| `cnn` | `w8-flatten-aug2` | 97.00 | 84.60 | 9,098 | 0.169 | 5.9 |
| `cnn` | `w8-flatten-bn` | 97.36 | 49.34 | 9,146 | 0.202 | 5.2 |
| `lstm` | `default` | 93.36 | 42.08 | 24,714 | 0.183 | 1.6 |

Ở seed 0, LSTM huấn luyện nhanh hơn CNN gốc (1.6 giây so với 6.0 giây) nhưng có nhiều tham số hơn, độ trễ p95 cao hơn và độ chính xác thấp hơn trên cả ảnh validation gốc lẫn ảnh dịch. CNN với augmentation tăng `val_shift4` thêm 35.50 điểm phần trăm so với CNN gốc, đổi lại `val_acc` giảm 0.38 điểm phần trăm.

## 4. Cấu hình đề xuất

Chọn `cnn / w8-flatten-aug2`. Ở seed 0, ngưỡng `val_acc` là 96,88%, thấp hơn CNN gốc 0,50 điểm phần trăm. Cấu hình này đạt `val_acc` 97,00% và có `val_shift4` cao nhất trong các cấu hình đạt ngưỡng.

Kết quả dưới đây là trung bình ± độ lệch chuẩn qua seed 0, 1 và 2. Độ lệch chuẩn tính theo điểm phần trăm.

| Cấu hình CNN | val_acc (%) | val_shift4 (%) | test_acc (%) | shift4_acc (%) |
|---|---:|---:|---:|---:|
| `w8-flatten` | 97.17 ± 0.19 | 50.42 ± 2.37 | 97.60 ± 0.12 | 52.39 ± 1.78 |
| `w8-flatten-aug2` | 96.89 ± 0.10 | 84.86 ± 0.84 | 97.59 ± 0.16 | 86.32 ± 0.85 |

Độ chính xác test trên ảnh gốc gần như giữ nguyên, còn ảnh dịch phải 4 pixel tăng 33,93 điểm phần trăm. Khi triển khai thực tế, ảnh bị cắt mất nét sát mép có thể khó nhận dạng hơn ảnh dịch trong thí nghiệm.

## Điểm cộng · Diffusion

U-Net được huấn luyện 3 epoch trên 55.000 ảnh bằng CPU. Sinh 64 ảnh với DDIM mất 7,44 giây ở 200 lần gọi mạng, 0,72 giây ở 20 lần và 0,18 giây ở 5 lần. Ở 20 lần, nhiều chữ số vẫn đọc được. Ở 5 lần, ảnh nhiễu hơn và một số chữ số khó nhận ra.
