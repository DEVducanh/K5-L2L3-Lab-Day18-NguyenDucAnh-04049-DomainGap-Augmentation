# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 04049
Link fork GitHub: https://github.com/DEVducanh/K5-L2L3-Lab-Day18-NguyenDucAnh-04049-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Máy cá nhân, CPU AMD Ryzen 7 7730U, YOLO26n

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Tôi đã rà hai tập bằng mắt với trang offline và xuất XML bằng lệnh `labels`. Trên tập test_real, kết quả so với nhãn gán sẵn là giữ nguyên 137 box, chỉnh 0 box, thêm 5 box và xóa 6 box; tập test có 108 box car và 34 box person. Trên tập real_train, kết quả là giữ nguyên 145 box, chỉnh 0 box, thêm 4 box và xóa 32 box; tập train có 137 box car và 12 box person. Mỗi box được đặt sát phần vật thể nhìn thấy và bỏ những vật nhỏ hơn ngưỡng hoặc không thuộc hai lớp. Tôi gặp trường hợp khó ở r024 khi hai người đứng gần nhau và ở r026 khi nhiều người có kích thước nhỏ: phải phân biệt người đi bộ với tạp chí 8×12 hoặc vật bị che, đồng thời không gắn nhãn người trên xe.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 62.2

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 54.7 | 61.6 | 47.7 | 81.5 |
| synth_only | 37.6 | 48.0 | 27.2 | 99.8 |

Baseline chỉ synthetic đạt AP50 synth rất cao 99.8 nhưng AP50 thật giảm còn 37.6 so với real_only 54.7. Theo quy tắc lab, domain gap là AP50 synth trừ AP50 thật của cùng lượt synth_only: 99.8 − 37.6 = 62.2. Hai tập khác biệt mạnh ở bối cảnh và độ sắc nét: ảnh synthetic trơn, camera ổn định, còn ảnh thật như r028 có vật che, bóng cây, giao thông và người đi bộ. Trong r028, `synth_only_misses.jpg` ghi nhận nhiều box đỏ; r011 và r020 cũng bỏ sót nhiều person/car vì vật nhỏ, xa hoặc che khuất. Khung vàng là dự đoán, xanh là vật tìm thấy, đỏ là vật bị bỏ sót.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Lượt thu1 giữ 30 ảnh thật nhưng thêm 200 ảnh synthetic theo seed 0, không lọc thêm; giả thuyết của tôi là synthetic tăng đa dạng nên AP50 thật sẽ cao hơn 54.7. Kết quả AP50 thật là 57.5, +2.8 điểm, nên tôi giữ chiến lược trộn và giảm synthetic để đo mức cần thiết. Lượt thu2 lấy 100 ảnh synthetic: kết quả là 57.6, tức gần bằng thu1 nhưng ổn định hơn và chỉ dùng ít dữ liệu hơn; theo batch thu2, box vẫn nằm đúng trên các car và person lớn, không thấy nhãn sai nổi bật. Lượt thu3 giữ nguyên dữ liệu thu2 và thêm `fliplr: 0.5` để đo riêng lật ngang. AP50 thật tăng từ 57.6 lên 62.6 (+5.0), nên lật ngang có tác dụng theo giả thuyết và tôi giữ phép này. Lượt thu4 giữ 100 synthetic, lật ngang và thêm `mosaic: 0.5`; kết quả là 65.8, cao nhất và tăng 11.1 điểm so với real_only. Ảnh `thu4_batch.jpg` cho thấy mosaic vẫn còn các vật thể nhận ra và box hợp lệ; `thu4_misses.jpg` cho thấy còn bỏ sót chủ yếu ở person nhỏ, car xa và vật bị che. Vì vậy tôi chọn thu4 làm cấu hình cuối.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 54.7 | 61.6 | 47.7 | 51.4 | 75.3 | 81.5 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 37.6 | 48.0 | 27.2 | 29.6 | 89.4 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 57.5 | 66.0 | 49.0 | 52.8 | 76.5 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 57.6 | 66.4 | 48.7 | 53.5 | 77.6 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 62.6 | 70.5 | 54.7 | 54.2 | 81.9 | 99.8 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 65.8 | 69.0 | 62.5 | 54.9 | 78.8 | 99.7 |

Tôi chọn cấu hình `thu4` vì AP50 thật 65.8 cao hơn 11.1 điểm so với `real_only` 54.7; AP50 car tăng 7.4 điểm và AP50 person tăng 14.8 điểm. Lần train chạy trên CPU với seed 0, 400 bước, kích thước 480 và freeze 10. Bằng chứng giới hạn là mọi cấu hình đều chọn theo cùng 24 ảnh test_real, vì vậy cấu hình có thể tối ưu cho tập này nhưng chưa chắc giữ được mức cải thiện trên tập riêng của Coach. Ngoài ra chỉ thử một seed và không chạy offline augmentation, nên kết quả có thể thay đổi do sampling synthetic và huấn luyện.
