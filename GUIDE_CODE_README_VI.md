# Hướng dẫn đọc hiểu code và chạy lại thí nghiệm Anomaly-Flow

Tài liệu này giải thích code trong repo theo đúng luồng thực thi của paper: dữ liệu đi vào thế nào, model được dựng ra sao, thí nghiệm local và federated chạy như thế nào, và mỗi bước tạo ra kết quả gì.

## 1. Bức tranh tổng quan

Repo này có 3 luồng chính:

1. `main.py` dùng để chạy thí nghiệm local và cross-evaluation giữa các tập dữ liệu.
2. `server.py` + `client.py` dùng để chạy federated learning với Flower.
3. `external_models.py` dùng để huấn luyện các mô hình truyền thống trên dữ liệu tổng hợp để mô phỏng phần "external models" trong paper.

Theo paper, quy trình nghiên cứu gồm 3 tầng:

1. Huấn luyện GANomaly trong môi trường FL để học đặc trưng đa miền.
2. Sinh dữ liệu tổng hợp từ generator đã học.
3. Dùng dữ liệu tổng hợp đó để huấn luyện các mô hình dị thể bên ngoài FL.

Code trong repo bám khá sát 3 tầng này.

## 2. Đọc code theo luồng thực thi

### 2.1 `main.py`: điểm vào cho local experiment

File này là entrypoint đơn giản nhất. Khi chạy, nó:

1. Nhận tên dataset huấn luyện qua `--train-dataset`.
2. Nhận danh sách dataset test qua `--test-datasets`.
3. Đọc siêu tham số từ `hps.json`.
4. Tạo dataset `NetFlowV2`.
5. Tạo trainer `GANomaly`.
6. Train trên tập benign của dataset huấn luyện.
7. Test trên chính dataset đó.
8. Test chéo trên các dataset trong `--test-datasets`.

Ý nghĩa:

1. Đây là bản chạy để tái hiện phần cross-evaluation trong paper.
2. Mỗi lần chạy là “train trên miền A, test trên miền A và các miền B/C”.
3. Kết quả phản ánh khả năng tổng quát hóa giữa các miền dữ liệu khác nhau.

### 2.2 `anomaly_flow/data/netflow.py`: nạp và tiền xử lý dữ liệu

Đây là nơi quyết định dữ liệu đầu vào có hình dạng gì.

Các bước chính:

1. Đọc file nén `.csv.gz` từ thư mục `datasets/`.
2. Tách các cột flag mạng thành nhiều cột nhỏ hơn bằng `split_flag_columns`.
3. Loại các cột gây rò rỉ hoặc làm lệch mô hình như IP, port, protocol chi tiết, `Attack`.
4. Loại giá trị vô hạn, null và giá trị vượt ngưỡng số học.
5. Chia `train/test` bằng `train_test_split`.
6. Chuẩn hóa dữ liệu về khoảng `[-1, 1]` bằng `MinMaxScaler`.
7. Trong train, chỉ lấy mẫu benign để học anomaly detection.
8. Tạo thêm validation để tìm ngưỡng anomaly score.

Ý nghĩa theo paper:

1. Việc chỉ train trên benign phản ánh kịch bản anomaly detection thực tế.
2. Việc bỏ IP/port giúp model không học “dấu vết” riêng của một dataset.
3. Validation được dùng để tìm ngưỡng phân loại bằng ROC/Youden index.

### 2.3 `anomaly_flow/data/dataset.py`: interface cho dataset

File này không chứa dữ liệu cụ thể, mà là lớp nền để chuẩn hóa cách dataset hoạt động.

Bạn nên hiểu file này như một hợp đồng:

1. Dataset phải có train, test, validation.
2. Dataset phải tách normal và anomalous.
3. Dataset phải cung cấp `configure()` để tạo pipeline `tf.data`.

Ý nghĩa:

1. Các trainer khác nhau có thể dùng chung cùng một kiểu dataset.
2. Code trở nên nhất quán, dễ thay dataset mới hơn.

### 2.4 `anomaly_flow/model/ganomaly_flow_nids.py`: kiến trúc model

Đây là nơi định nghĩa kiến trúc GANomaly đã được chỉnh cho network flow tabular data.

Thành phần:

1. `Encoder`: nén input 52 chiều xuống latent vector.
2. `Decoder`: tái tạo ngược từ latent vector ra 52 đặc trưng.
3. `Discriminator`: phân biệt mẫu thật và mẫu sinh.
4. `ganomaly_model()`: ghép encoder → decoder → discriminator thành pipeline hoàn chỉnh.

Ý nghĩa theo paper:

1. Paper nói model gốc dùng convolution cho ảnh, còn repo này đổi sang dense layers vì dữ liệu là bảng số.
2. Dạng kiến trúc này phục vụ anomaly score: mẫu nào tái tạo kém thì điểm bất thường cao hơn.
3. Output cuối dùng sigmoid để phục vụ phân biệt thật/giả.

### 2.5 `anomaly_flow/train/trainer_flow_nids.py`: nơi điều khiển train/test

Đây là file quan trọng nhất.

Nó làm 4 việc lớn:

1. Khởi tạo encoder, decoder, discriminator.
2. Khởi tạo optimizer, loss, metric.
3. Viết vòng train theo epoch và theo batch.
4. Viết logic validation, chọn ngưỡng và lưu model tốt nhất.

Điểm cần chú ý:

1. Trong mỗi batch train, chỉ dùng `train_normal`.
2. Sau mỗi epoch, trainer chạy validation để tính ROC-AUC và F1.
3. Threshold được chọn bằng ROC curve và Youden index.
4. Model tốt nhất được lưu trong thư mục `log/<dataset>/results/...`.

Ý nghĩa theo paper:

1. Đây là phần phản ánh “train chỉ trên benign data”.
2. Đây là phần tạo ra số liệu trong bảng kết quả local/cross-evaluation.
3. Đây cũng là nơi sinh anomaly score và phân loại benign/DDoS.

### 2.6 `server.py`: FL server

File này dựng Flower server.

Luồng chạy:

1. Đọc `hps.json`.
2. Tạo một model khởi tạo ban đầu bằng `pretrain()`.
3. Dùng `FedAvg` để tổng hợp trọng số từ các client.
4. Chạy `NUM_ROUNDS = 10` vòng FL.

Ý nghĩa:

1. Đây là tầng hợp nhất tri thức từ nhiều miền dữ liệu.
2. `pretrain()` chỉ để có bộ trọng số ban đầu cho server.
3. Các metric của client sẽ được server tổng hợp theo `average_metrics()`.

### 2.7 `client.py`: FL client

Đây là phía huấn luyện cục bộ trên từng silo.

Nó làm các việc sau:

1. Nạp dataset theo tham số `--dataset`.
2. Có thể giới hạn số mẫu train bằng `--train_size`.
3. Tạo trainer `GANomaly`.
4. Nhận trọng số global từ server.
5. Fine-tune local trên benign data.
6. Gửi trọng số và metric ngược lại server.

Ý nghĩa:

1. Đây là phần “mỗi miền tự huấn luyện local nhưng không chia data thô”.
2. `fit()` là nơi thực hiện train local.
3. `evaluate()` là nơi tính kết quả sau mỗi vòng FL.

### 2.8 `external_models.py`: mô hình ngoài FL

File này mô phỏng phần external models trong paper.

Nó:

1. Đọc dataset thật và dataset cross-domain.
2. Ghép thêm synthetic data nếu bật `APPLY_SYNTHETIC`.
3. Scale dữ liệu.
4. Chạy GridSearch cho `RandomForest`, `LogisticRegression`, `IsolationForest`, `XGBoost`.
5. Đánh giá trên tập local và cross-evaluation.

Ý nghĩa:

1. Đây là tầng chứng minh synthetic data có thể dùng để train model dị thể.
2. Đây là phần bám với kết luận paper về “sharing synthetic data / pre-trained models”.

### 2.9 `anomaly_flow/view/*`: trực quan hóa

Hai file chính là:

1. `roc_plot.py`
2. `distribution_plot.py`

Ý nghĩa:

1. Dùng để vẽ ROC curve và phân phối anomaly score.
2. Hữu ích khi bạn muốn kiểm tra model có thật sự tách được benign và anomalous hay không.

### 2.10 `hps.json`: toàn bộ hyperparameter

File này là cấu hình trung tâm.

Các tham số đáng chú ý:

1. `epochs`: số epoch train.
2. `batch_size`: kích thước batch.
3. `learning_rate`: learning rate cho Adam.
4. `latent_vector_size`: kích thước latent space.
5. `adversarial_loss_weight`, `contextual_loss_weight`, `enc_loss_weight`: trọng số các loss.

Ý nghĩa:

1. Nếu muốn tái hiện paper, đây là nơi cần kiểm soát đầu tiên.
2. Nếu kết quả lệch nhiều, thường nên kiểm tra file này trước.

## 3. Ý nghĩa các bước chạy theo paper

### 3.1 Local experiment

Mục tiêu:

1. Train model trên một dataset.
2. Test ngay trên dataset đó.
3. Test chéo sang các dataset còn lại.

Bạn dùng nó để trả lời câu hỏi:

1. Model học tốt trong miền đã thấy đến đâu.
2. Model tụt hiệu năng ra sao khi sang miền khác.

### 3.2 Federated learning

Mục tiêu:

1. Mỗi miền huấn luyện local trên dữ liệu của chính nó.
2. Chỉ gửi trọng số về server, không gửi dữ liệu thô.
3. Server tổng hợp thành global model.

Bạn dùng nó để trả lời câu hỏi:

1. Học hợp tác có giúp tổng quát hóa tốt hơn không.
2. FL có giảm phụ thuộc vào dữ liệu của từng miền riêng lẻ không.

### 3.3 External models

Mục tiêu:

1. Dùng dữ liệu synthetic sinh ra từ GAN để huấn luyện model khác.
2. Kiểm tra khả năng chuyển giao sang entity ngoài FL.

Bạn dùng nó để trả lời câu hỏi:

1. Synthetic data có đủ hữu ích để train mô hình khác không.
2. Mô hình ngoài FL có nhận diện được DDoS từ miền mới không.

## 4. Hướng dẫn chạy lại code trên Windows

Repo này dùng script Bash nên trên Windows có 2 cách chạy:

1. Dùng Git Bash hoặc WSL để chạy các file `.sh`.
2. Dùng PowerShell và gõ lệnh Python trực tiếp.

### 4.1 Chuẩn bị môi trường

Tạo virtual environment:

```powershell
py -m venv .env
```

Kích hoạt môi trường trong PowerShell:

```powershell
.\.env\Scripts\Activate.ps1
```

Cài dependencies:

```powershell
pip install -r requirements.txt
```

Ý nghĩa:

1. Tách dependency của project khỏi Python hệ thống.
2. Đảm bảo đúng version `tensorflow`, `flwr`, `scikit-learn`, `anomaly-toolbox`.

### 4.2 Chuẩn bị dữ liệu

Tạo thư mục `datasets/` ở root project, rồi đặt đúng tên file:

1. `NF-CSE-CIC-IDS2018-v2-DDoS-downsample.csv.gz`
2. `NF-BoT-IoT-v2-DDoS-downsample.csv.gz`
3. `NF-ToN-IoT-v2-DDoS-downsample.csv.gz`
4. `NF-UNSW-NB15-v2-downsample.csv.gz` nếu muốn chạy `external_models.py`

Ý nghĩa:

1. Các script đang hard-code đúng tên file này.
2. Sai tên file là code không load được dataset.

### 4.3 Chạy local experiment

Nếu dùng Git Bash hoặc WSL:

```bash
bash experiments.sh
```

Nếu muốn chạy từng kịch bản thủ công trong PowerShell, dùng các lệnh sau:

```powershell
python main.py --train-dataset NF-CSE-CIC-IDS2018-v2-DDoS-downsample --test-datasets NF-BoT-IoT-v2-DDoS-downsample NF-ToN-IoT-v2-DDoS-downsample
python main.py --train-dataset NF-BoT-IoT-v2-DDoS-downsample --test-datasets NF-CSE-CIC-IDS2018-v2-DDoS-downsample NF-ToN-IoT-v2-DDoS-downsample
python main.py --train-dataset NF-ToN-IoT-v2-DDoS-downsample --test-datasets NF-CSE-CIC-IDS2018-v2-DDoS-downsample NF-BoT-IoT-v2-DDoS-downsample
```

Ý nghĩa của từng lệnh:

1. Dòng 1: train trên CICIDS-2018, test chéo sang Bot-IoT và TON-IoT.
2. Dòng 2: train trên Bot-IoT, test chéo sang CICIDS-2018 và TON-IoT.
3. Dòng 3: train trên TON-IoT, test chéo sang CICIDS-2018 và Bot-IoT.

Nếu muốn giảm số mẫu train, thêm `--train_size`:

```powershell
python main.py --train-dataset NF-CSE-CIC-IDS2018-v2-DDoS-downsample --train_size 50000 --test-datasets NF-BoT-IoT-v2-DDoS-downsample NF-ToN-IoT-v2-DDoS-downsample
```

Ý nghĩa:

1. Chỉ lấy một phần dữ liệu train để chạy nhanh hơn.
2. Hữu ích khi bạn muốn debug pipeline trước khi chạy full dataset.

### 4.4 Chạy federated learning

Luồng FL có 2 phần: server và client.

#### Cách 1: chạy thủ công từng terminal

Terminal 1:

```powershell
python server.py
```

Terminal 2, 3, 4:

```powershell
python client.py --dataset NF-CSE-CIC-IDS2018-v2-DDoS-downsample --train_size 300000
python client.py --dataset NF-ToN-IoT-v2-DDoS-downsample --train_size 100000
python client.py --dataset NF-BoT-IoT-v2-DDoS-downsample
```

Ý nghĩa:

1. Server phải chạy trước để chờ client kết nối.
2. Mỗi client mô phỏng một silo/dataset khác nhau.
3. `train_size` chỉ áp dụng cho client, không phải cho `main.py` trước đây.

#### Cách 2: dùng `run.sh`

Sau khi đã sửa script như trong repo hiện tại, có thể chạy:

```bash
bash run.sh
```

Ý nghĩa:

1. Script sẽ mở server trước.
2. Sau đó khởi động 3 client.
3. Cuối cùng chờ toàn bộ tiến trình kết thúc.

### 4.5 Chạy external models

Trước hết, nếu muốn phần simple/external models, hãy cài EFC package theo hướng dẫn trong `auxiliary_scripts/install-efc.sh`.

Sau đó chạy:

```powershell
python external_models.py
```

Ý nghĩa:

1. Script này không train GANomaly nữa.
2. Nó dùng synthetic data để train các mô hình như RF, IF, XGBoost, MLP.
3. Đây là phần bám với đánh giá model dị thể trong paper.

## 5. Đọc kết quả ở đâu

Sau khi chạy, hãy chú ý các nơi sau:

1. `logs/`: TensorBoard summary.
2. `log/<dataset>/results/auc_rc/`: model và metric theo AUC-RC tốt nhất.
3. `log/<dataset>/results/auc_roc/`: model và metric theo AUC-ROC tốt nhất.
4. `log/<dataset>/federated_results.json`: kết quả evaluation trong FL client.

Ý nghĩa:

1. Đây là các artifact để so sánh lại với bảng kết quả trong paper.
2. Nếu cần trace lỗi, kiểm tra đây trước thay vì chỉ nhìn console.

## 6. Những điểm cần hiểu đúng khi đọc code

1. Model chỉ train trên benign data, không phải supervised classification đầy đủ.
2. Threshold không phải hằng số; nó được suy ra từ validation bằng ROC/Youden index.
3. Cross-evaluation là phần quan trọng nhất để thấy mức độ generalization.
4. FL ở đây nhằm chia sẻ trọng số, không chia sẻ dữ liệu gốc.
5. Synthetic data được dùng để huấn luyện model bên ngoài FL, không phải để thay thế toàn bộ pipeline.

## 7. Ghi chú thực hành

1. Nếu chỉ muốn kiểm tra pipeline, hãy chạy `main.py` trên một dataset trước.
2. Nếu muốn kiểm tra paper end-to-end, tiếp theo hãy chạy FL.
3. Nếu muốn xem ý tưởng chia sẻ dữ liệu tổng hợp có hữu ích không, chạy `external_models.py` sau cùng.

## 8. Tóm tắt ngắn

Nếu chỉ nhớ một điều thì là:

1. `main.py` = local/cross-evaluation.
2. `server.py` + `client.py` = federated learning.
3. `external_models.py` = mô hình bên ngoài dùng synthetic data.
4. `anomaly_flow/data/*` = chuẩn bị dữ liệu.
5. `anomaly_flow/model/*` = kiến trúc GANomaly cho network flow.
6. `anomaly_flow/train/*` = logic train, threshold, lưu model, đánh giá.
