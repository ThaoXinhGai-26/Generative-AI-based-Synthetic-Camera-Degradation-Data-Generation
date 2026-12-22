# PROJECT_STRUCTURE.md

## 1. Mục đích

Tài liệu này mô tả cấu trúc thư mục, chức năng từng thành phần và luồng
xử lý dữ liệu của dự án **Generative AI-based Synthetic Camera
Degradation Data Generation**.

Nguyên tắc tổ chức: - Tách biệt dữ liệu gốc, dữ liệu đã tiền xử lý và dữ
liệu tổng hợp. - Tách mã nguồn mô hình khỏi mã huấn luyện và đánh giá. -
Lưu cấu hình, metadata và kết quả để có thể tái lập thí nghiệm. - Chỉ
tạo module khi dự án thực sự cần sử dụng.

## 2. Cấu trúc thư mục tổng thể

``` text
Synthetic_Camera_Degradation/
│
├── configs/
│   ├── dataset.yaml
│   ├── degradation.yaml
│   ├── model.yaml
│   ├── training.yaml
│   └── evaluation.yaml
│
├── datasets/
│   ├── raw/
│   │   ├── ACDC/
│   │   └── BDD100K/
│   ├── processed/
│   │   ├── train/
│   │   ├── val/
│   │   └── test/
│   ├── synthetic/
│   │   ├── fog/
│   │   ├── rain/
│   │   ├── blur/
│   │   ├── noise/
│   │   ├── low_light/
│   │   ├── glare/
│   │   └── occlusion/
│   └── annotations/
│       ├── labels/
│       └── metadata/
│
├── models/
│   ├── gan/
│   │   ├── generator.py
│   │   └── discriminator.py
│   ├── diffusion/
│   │   ├── unet.py
│   │   └── diffusion_model.py
│   └── image_translation/
│       └── translator.py
│
├── trainers/
│   ├── base_trainer.py
│   ├── gan_trainer.py
│   └── diffusion_trainer.py
│
├── losses/
│   ├── adversarial_loss.py
│   ├── reconstruction_loss.py
│   ├── perceptual_loss.py
│   └── consistency_loss.py
│
├── evaluation/
│   ├── image_quality.py
│   ├── similarity.py
│   ├── diversity.py
│   ├── metrics.py
│   └── evaluate.py
│
├── scripts/
│   ├── download_dataset.py
│   ├── preprocess.py
│   ├── generate_degradation.py
│   ├── train.py
│   ├── inference.py
│   └── test.py
│
├── utils/
│   ├── io.py
│   ├── image_utils.py
│   ├── seed.py
│   └── logger.py
│
├── checkpoints/
│   └── .gitkeep
├── experiments/
│   └── .gitkeep
├── results/
│   ├── fog/
│   ├── blur/
│   ├── rain/
│   └── comparison/
├── tests/
│   ├── test_dataset.py
│   ├── test_degradation.py
│   └── test_metrics.py
├── docs/
│   └── PROJECT_STRUCTURE.md
│
├── .gitignore
├── README.md
├── requirements.txt
└── main.py
```

Đây là cấu trúc mục tiêu, không phải danh sách bắt buộc phải tạo ngay.
Có thể bổ sung hoặc lược bỏ module theo phương pháp thực tế được lựa
chọn.

## 3. Chức năng từng thư mục

### 3.1. `configs/` -- Cấu hình

Chứa các tệp YAML để điều chỉnh thí nghiệm mà không phải sửa mã nguồn.

  Tệp                  Chức năng
  -------------------- ----------------------------------------------------
  `dataset.yaml`       Đường dẫn dữ liệu, kích thước ảnh và cách chia tập
  `degradation.yaml`   Loại suy giảm và tham số mô phỏng
  `model.yaml`         Kiến trúc và tham số mô hình
  `training.yaml`      Batch size, learning rate, epoch, optimizer, seed
  `evaluation.yaml`    Chỉ số và thiết lập đánh giá

Ví dụ, `degradation.yaml` có thể lưu cường độ Gaussian Noise, mức Motion
Blur hoặc thông số điều chỉnh độ sáng.

### 3.2. `datasets/` -- Quản lý dữ liệu

Đây là khu vực quản lý toàn bộ dữ liệu hình ảnh.

-   `raw/`: dữ liệu tải trực tiếp từ nguồn như ACDC hoặc BDD100K. Giữ
    nguyên dữ liệu gốc, không chỉnh sửa đè lên.
-   `processed/`: dữ liệu đã kiểm tra, chuẩn hóa, đổi kích thước hoặc
    chuyển đổi định dạng cần thiết.
-   `synthetic/`: ảnh suy giảm được tạo bằng phép mô phỏng hoặc mô hình
    Generative AI.
-   `annotations/`: nhãn, metadata và thông tin liên kết ảnh nguồn với
    ảnh tổng hợp.

Mỗi ảnh tổng hợp nên lưu các thông tin: ID ảnh nguồn, loại suy giảm, mức
độ suy giảm, phương pháp/mô hình tạo ảnh, phiên bản cấu hình và đường
dẫn ảnh đầu ra.

Không mặc định mọi phép biến đổi đều giữ nguyên annotation. Với ảnh bị
che khuất hoặc biến đổi làm thay đổi nội dung, cần kiểm tra tính hợp lệ
của nhãn.

### 3.3. `models/` -- Kiến trúc mô hình

Chứa định nghĩa kiến trúc và các thành phần của mô hình tạo ảnh.

-   `gan/`: Generator và Discriminator nếu sử dụng GAN.
-   `diffusion/`: U-Net và các thành phần Diffusion nếu sử dụng mô hình
    khuếch tán.
-   `image_translation/`: các module chuyển đổi ảnh từ miền ảnh bình
    thường sang miền ảnh suy giảm.

Không bắt buộc triển khai đồng thời GAN và Diffusion. Chỉ giữ những kiến
trúc được lựa chọn trong phạm vi nghiên cứu.

### 3.4. `trainers/` -- Huấn luyện

Quản lý vòng lặp huấn luyện và cập nhật tham số.

-   `base_trainer.py`: chức năng huấn luyện dùng chung, nếu cần.
-   `gan_trainer.py`: quy trình huấn luyện GAN.
-   `diffusion_trainer.py`: quy trình huấn luyện Diffusion.

Trainer có thể phụ trách nạp dữ liệu, tính loss, cập nhật optimizer, ghi
log và lưu checkpoint.

### 3.5. `losses/` -- Hàm mất mát

-   `adversarial_loss.py`: loss đối kháng cho GAN.
-   `reconstruction_loss.py`: loss tái tạo ảnh.
-   `perceptual_loss.py`: loss dựa trên đặc trưng cảm nhận.
-   `consistency_loss.py`: loss ràng buộc tính nhất quán, nếu phương
    pháp cần.

Việc lựa chọn loss phụ thuộc kiến trúc và mục tiêu thực nghiệm; không
phải tất cả đều cần sử dụng.

### 3.6. `evaluation/` -- Đánh giá

  Tệp                  Vai trò
  -------------------- ------------------------------
  `image_quality.py`   Đo chất lượng ảnh
  `similarity.py`      Đo mức độ tương đồng
  `diversity.py`       Đánh giá độ đa dạng
  `metrics.py`         Tổng hợp các hàm tính chỉ số
  `evaluate.py`        Điều phối quy trình đánh giá

Các chỉ số có thể khảo sát gồm PSNR, SSIM, LPIPS và FID. Cần chọn chỉ số
phù hợp với mục tiêu từng thí nghiệm; không nên dùng một chỉ số duy nhất
để kết luận chất lượng ảnh.

Nếu cần đánh giá dữ liệu tổng hợp có giúp cải thiện mô hình phát hiện
vật thể hay không, có thể bổ sung đánh giá downstream bằng một mô hình
Computer Vision phù hợp.

### 3.7. `scripts/` -- Chương trình thực thi

  -----------------------------------------------------------------------
  Tệp                                 Chức năng
  ----------------------------------- -----------------------------------
  `download_dataset.py`               Hỗ trợ tải/chuẩn bị dữ liệu theo
                                      hướng dẫn của nguồn

  `preprocess.py`                     Tiền xử lý dữ liệu

  `generate_degradation.py`           Tạo ảnh suy giảm

  `train.py`                          Khởi chạy huấn luyện

  `inference.py`                      Sinh ảnh bằng mô hình đã huấn luyện

  `test.py`                           Chạy kiểm thử hoặc kiểm tra nhanh
  -----------------------------------------------------------------------

Các script nên đọc tham số từ `configs/`, tránh ghi cứng đường dẫn máy
cá nhân.

### 3.8. `utils/` -- Tiện ích dùng chung

-   `io.py`: đọc/ghi ảnh, cấu hình và metadata.
-   `image_utils.py`: các thao tác xử lý ảnh dùng chung.
-   `seed.py`: thiết lập seed để hỗ trợ tái lập.
-   `logger.py`: ghi log và thông tin thực nghiệm.

Chỉ đặt tại đây các hàm được nhiều module sử dụng; tránh biến `utils/`
thành nơi chứa mọi đoạn code chưa phân loại.

### 3.9. `checkpoints/` -- Trọng số mô hình

Lưu checkpoint trong quá trình huấn luyện, có thể chia theo kiến trúc
như `gan/` và `diffusion/`. Tên checkpoint nên thể hiện mô hình và mã
thí nghiệm. Không đưa tệp lớn lên Git nếu không có nhu cầu và cơ chế lưu
trữ phù hợp.

### 3.10. `experiments/` -- Hồ sơ thí nghiệm

Lưu cấu hình đã dùng, log, phiên bản và kết quả tóm tắt của từng lần
chạy.

Ví dụ:

``` text
experiments/
├── exp_001_fog/
│   ├── config.yaml
│   └── metrics.json
└── exp_002_motion_blur/
    ├── config.yaml
    └── metrics.json
```

Mỗi thí nghiệm nên có mã riêng để truy ngược kết quả về cấu hình và mô
hình đã tạo ra kết quả đó.

### 3.11. `results/` -- Kết quả đầu ra

Lưu ảnh trực quan, ảnh so sánh trước/sau suy giảm, biểu đồ loss, biểu đồ
metric và bảng tổng hợp phục vụ báo cáo.

Phân biệt `results/` với `datasets/synthetic/`: ảnh tổng hợp được chọn
làm dữ liệu chính thức cần quản lý trong `datasets/synthetic/`;
`results/` chủ yếu phục vụ phân tích và trình bày.

### 3.12. `tests/` -- Kiểm thử

-   `test_dataset.py`: kiểm tra khả năng đọc dữ liệu và metadata.
-   `test_degradation.py`: kiểm tra các phép biến đổi suy giảm.
-   `test_metrics.py`: kiểm tra hàm tính chỉ số.

### 3.13. `docs/` -- Tài liệu dự án

Chứa tài liệu thiết kế, hướng dẫn thực nghiệm, ghi chú kỹ thuật và các
tài liệu bổ sung. `PROJECT_STRUCTURE.md` mô tả cấu trúc repository;
`README.md` giới thiệu dự án và hướng dẫn bắt đầu.

## 4. Luồng xử lý dữ liệu

``` text
       Dataset nguồn
      (ACDC, BDD100K,...)
               |
               v
       datasets/raw/
               |
               v
       Tiền xử lý dữ liệu
       scripts/preprocess.py
               |
               v
       datasets/processed/
               |
               v
      Mô phỏng / Generative AI
       (Fog, Rain, Blur, Noise...)
               |
               v
       datasets/synthetic/
               |
               v
       Đánh giá chất lượng ảnh
           evaluation/
               |
               v
       results/ + experiments/
```

Luồng trên là mô tả tổng quát. Tùy phương pháp, quá trình huấn luyện có
thể cần ảnh tham chiếu, cặp ảnh tương ứng hoặc dữ liệu không ghép cặp.

## 5. Quy ước quản lý dữ liệu

### 5.1. Không chỉnh sửa dữ liệu gốc

Dữ liệu trong `datasets/raw/` được xem là bản gốc. Mọi thao tác xử lý
cần tạo dữ liệu mới trong `processed/` hoặc `synthetic/`.

### 5.2. Quy ước đặt tên ảnh

Đề xuất quy tắc:

``` text
{source_id}_{degradation}_{severity}_{method}.{ext}
```

Ví dụ:

``` text
000123_fog_medium_diffusion.png
000124_motion_blur_high_simulation.png
000125_noise_low_gan.png
```

Tên file là quy ước đề xuất; thông tin chi tiết vẫn cần được lưu trong
metadata.

### 5.3. Metadata minh họa

``` json
{
  "image_id": "000123_fog_medium_diffusion",
  "source_image": "000123.png",
  "degradation_type": "fog",
  "severity": "medium",
  "generation_method": "diffusion",
  "config_version": "exp_001",
  "output_path": "datasets/synthetic/fog/000123_fog_medium_diffusion.png"
}
```

Có thể điều chỉnh schema theo dataset và pipeline thực tế.

### 5.4. Quản lý dữ liệu lớn

-   Không commit toàn bộ dataset, checkpoint và kết quả dung lượng lớn
    lên Git.
-   Ghi rõ cách tải dữ liệu, phiên bản và đường dẫn trong tài liệu.
-   Dùng `.gitignore` để loại trừ dữ liệu và tệp sinh tự động.
-   Tuân thủ giấy phép và điều khoản sử dụng của từng dataset.

## 6. Nguyên tắc phát triển mã nguồn

1.  Mỗi module đảm nhiệm một nhiệm vụ rõ ràng.
2.  Đường dẫn và tham số thực nghiệm được quản lý qua cấu hình.
3.  Các phép biến đổi ảnh có tham số kiểm soát và có thể tái lập.
4.  Kết quả thực nghiệm gắn với cấu hình, checkpoint và phiên bản mã
    nguồn tương ứng.
5.  Không đưa API key hoặc thông tin bí mật vào repository.
6.  Viết kiểm thử cho các thành phần quan trọng trước khi mở rộng
    pipeline.

## 7. Triển khai theo giai đoạn

### Giai đoạn 1 -- Khảo sát dữ liệu và baseline

Tập trung vào `datasets/`, `configs/`, `scripts/`, `utils/` và
`results/`.

Mục tiêu: đọc dữ liệu, tổ chức tập ảnh và thử tạo một số dạng suy giảm
cơ bản.

### Giai đoạn 2 -- Generative AI

Bổ sung `models/`, `trainers/`, `losses/`, `checkpoints/` và
`experiments/`.

Mục tiêu: triển khai, huấn luyện và thử nghiệm mô hình tạo ảnh suy giảm.

### Giai đoạn 3 -- Đánh giá và hoàn thiện

Hoàn thiện `evaluation/`, `tests/`, `docs/` và `results/`.

Mục tiêu: đánh giá ảnh tổng hợp, kiểm tra khả năng tái lập và hoàn thiện
tài liệu.

## 8. Kết luận

Cấu trúc này hỗ trợ toàn bộ vòng đời đề tài: từ khảo sát và chuẩn bị dữ
liệu, mô phỏng suy giảm, nghiên cứu Generative AI, tạo Synthetic Dataset
đến đánh giá kết quả.

Trong quá trình triển khai, có thể điều chỉnh cấu trúc nhưng cần duy trì
sự phân tách rõ ràng giữa **dữ liệu gốc -- dữ liệu đã xử lý -- dữ liệu
tổng hợp -- mô hình -- thực nghiệm -- kết quả**.
