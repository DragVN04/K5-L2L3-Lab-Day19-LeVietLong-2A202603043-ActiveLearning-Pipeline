# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo** là `yolo26n.pt` đã huấn luyện trên COCO. Baseline chạy trực tiếp từ weight này và ánh xạ `person` thành `pedestrian`. Mỗi vòng huấn luyện lại từ cùng weight trên tập nhãn tích lũy, với 50 epoch, kích thước ảnh đầu vào 640 và `freeze=23`. [Baseline](results/baseline/metrics.json) · [Cấu hình vòng 3](results/round3/metrics.json)
- **Bộ test** có 30 ảnh và 104 box, gồm 83 `car`, 11 `truck` và 10 `pedestrian`. Có 3 ảnh đã duyệt không có box. Cả năm lượt đánh giá dùng cùng bộ test đã chốt theo SHA-256. [Nhãn test](labels/test.xml) · [SHA-256](labels/test.sha256)
- **Cách tôi chọn 20 ảnh vòng 0 và lý do**. Danh sách khớp với kết quả của `al.py init --seed 42`, lấy 2–3 ảnh từ mỗi đoạn trong 7 đoạn ghi của pool. Hai ảnh được chọn gần nhau nhất trong cùng đoạn cách nhau 3,25 giây. Cách lấy mẫu này giúp tập khởi đầu có nhiều bối cảnh và giảm số khung hình liên tiếp quá giống nhau. Nhãn vòng 0 có 38 `car`, 4 `truck` và 5 `pedestrian`. [Danh sách vòng 0](selections/round0.txt) · [Danh mục ảnh](data/frames.csv) · [Nhãn vòng 0](labels/round0.xml)
- **Quy ước tôi tự thêm khi gán nhãn**. Trong `d19_272`, xe nhà di động thân lớn được gán `truck` khi phần cabin nhìn thấy đủ để nhận ra xe tự hành. [Nhãn test](labels/test.xml)

## 2. Kết quả từng phase

AP50 đo chất lượng phát hiện theo lớp tại ngưỡng IoU 0,50. mAP50 là trung bình AP50 của ba lớp có nhãn trong bộ test. Precision, Recall và F1 trong bảng được tính tại ngưỡng độ tin cậy 0,25. [Bảng kết quả do `al.py summary` sinh](results/summary.md)

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.695 | 0.837 | 0.788 | 0.812 | 0.878 | 0.389 | 0.819 |
| round0 | 20 | 0.700 | 0.876 | 0.817 | 0.846 | 0.932 | 0.463 | 0.704 |
| round1 | 35 | 0.732 | 0.853 | 0.837 | 0.845 | 0.944 | 0.419 | 0.833 |
| round2 | 50 | 0.779 | 0.856 | 0.856 | 0.856 | 0.952 | 0.569 | 0.815 |
| round3 | 65 | 0.724 | 0.846 | 0.846 | 0.846 | 0.954 | 0.435 | 0.783 |

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---:|---|
| round1 | 15/15 | 65 / 0 / 0 / 5 / 2 | `d19_276`, điểm 0,9448 với 7 dự đoán ở ngưỡng 0,05. Các xe đứng sát nhau ở giao lộ và rơ-moóc trong vùng tối có thể làm model khó tách từng xe. [Điểm chọn](results/round0/scores.csv) · [Số box đã sửa](labels/round1.edits.json) |
| round2 | 15/15 | 55 / 1 / 0 / 1 / 2 | `d19_172`, điểm 0,8396 với 10 dự đoán ở ngưỡng 0,05. Nhiều xe ở các làn khác nhau, một số xe bị che hoặc chỉ chiếm vài pixel ở phía xa. [Điểm chọn](results/round1/scores.csv) · [Số box đã sửa](labels/round2.edits.json) |
| round3 | 15/15 | 28 / 1 / 0 / 0 / 0 | `d19_057` và `d19_061` cùng có điểm 0,5000 vì model không sinh box ở ngưỡng 0,05. Xe phía xa và vùng bóng cây là các chi tiết cần rà khi model trả về ảnh trống. Sau khi duyệt, cả hai ảnh có 0 box hợp lệ. [Điểm chọn](results/round2/scores.csv) · [Số box đã sửa](labels/round3.edits.json) · [Nhãn vòng 3](labels/round3.xml) |

## 4. Phân tích

- **So sánh với baseline COCO.** Vòng 2 có mAP50 cao nhất, tăng từ 0,695 lên 0,779. Ở vòng này, `truck` cải thiện nhiều nhất, từ 0,389 lên 0,569, và vẫn có AP50 thấp nhất trong ba lớp. `car` tăng từ 0,878 lên 0,952, còn `pedestrian` từ 0,819 xuống 0,815. Ở vòng 3, `car` đạt 0,954, `truck` đạt 0,435 và `pedestrian` đạt 0,783. mAP50 vòng 3 là 0,724, cao hơn baseline 0,029 và thấp hơn vòng 2 khoảng 0,055. [Baseline](results/baseline/metrics.json) · [Vòng 2](results/round2/metrics.json) · [Vòng 3](results/round3/metrics.json)
- **Vì sao `truck` vẫn khó.** Trong 65 ảnh train, `car` có 181 box, `truck` có 10 và `pedestrian` có 12. Cả 29 box trong 15 ảnh bổ sung ở vòng 3 đều là `car`. Thiếu ví dụ của hai lớp ít gặp là một giả thuyết cho mức giảm AP50 của chúng. Bộ test chỉ có 11 `truck` và 10 `pedestrian`, nên vài dự đoán sai có thể ảnh hưởng rõ đến điểm. Môi trường PyTorch của vòng 3 là bản CPU, còn các vòng trước ghi bản CUDA. Các kết quả hiện có chưa tách được ảnh hưởng của dữ liệu và môi trường chạy. [Nhãn train](labels/) · [Vòng 2](results/round2/metrics.json) · [Vòng 3](results/round3/metrics.json)
- **Bỏ sót ở `d19_042`.** Vòng 3 không có dự đoán `pedestrian` ở ngưỡng 0,25 cho người trên vỉa hè bên phải. Box nhãn rộng 10 px và cao 31 px. Người đứng trong vùng râm cạnh thân cây, nên biên của cơ thể khó tách khỏi nền. [Nhãn test](labels/test.xml) · [Dự đoán vòng 3](results/round3/test_predictions.csv)
- **Nhận nhầm ở `d19_070`.** Vòng 3 dự đoán xe bán tải có thùng dụng cụ chuyên dụng là `car` với độ tin cậy 0,4589, trong khi nhãn là `truck`. Hai box có IoU khoảng 0,984, cho thấy lỗi nằm ở phân lớp. Phần cabin giống pickup thường có thể là nguyên nhân. [Nhãn test](labels/test.xml) · [Dự đoán vòng 3](results/round3/test_predictions.csv)
- **Ảnh model chọn so với vòng 0.** Vòng 0 lấy mẫu rải trên 7 đoạn ghi. Các vòng sau ưu tiên ảnh có dự đoán gần mức tin cậy 0,5, đồng thời lọc ảnh quá gần nhau theo thời gian hoặc gần như trùng hình. Ở lượt chọn cho vòng 1, trung vị độ bất định là 0,8416 với ảnh được chọn và 0,4542 với ảnh còn lại. Ảnh được chọn ở hai vòng đầu có trung vị 5 dự đoán ở ngưỡng 0,05, phù hợp với các cảnh nhiều xe như `d19_276` và `d19_172`. [Vòng 0](selections/round0.txt) · [Điểm chọn vòng 1](results/round0/scores.csv) · [Điểm chọn vòng 2](results/round1/scores.csv)

## 5. Giới hạn

- Bộ test chỉ gồm 10 ảnh từ mỗi đoạn `R04`, `R05` và `R06`. Các khung hình cùng đoạn có thể chia sẻ góc quay, ánh sáng và phương tiện, nên 30 ảnh chỉ phản ánh một số bối cảnh giao thông. Điểm giữa các vòng cho biết mức thay đổi trên bộ test cố định này. Muốn đánh giá rộng hơn cần thêm video độc lập, nhất là cảnh có xe tải và người đi bộ. [Danh mục ảnh](data/frames.csv)
- Kết quả dừng ở **vòng 3**, vòng tùy chọn cuối của bài lab. `models/final.pt` có cùng SHA-256 với model vòng 3. Với thêm hai giờ, tôi sẽ dành thời gian gán thêm ảnh pool có xe tải hoặc người đi bộ nhỏ, bị che và trong vùng râm. Sau đó, tôi sẽ so sánh các cách chọn ảnh ở cùng ngân sách gán nhãn trên một tập validation lấy từ đoạn ghi độc lập, rồi dùng bộ test đã chốt để đánh giá cuối. [Quy trình bài lab](README.md) · [Kết quả vòng 3](results/round3/metrics.json)
