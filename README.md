# Generative AI-based Synthetic Camera Degradation Data Generation
Tạo dữ liệu camera suy giảm chất lượng tổng hợp bằng Generative AI
## 1. Giới thiệu đề tài
Đề tài nghiên cứu và ứng dụng các mô hình Generative AI nhằm tạo ra
dữ liệu hình ảnh camera bị suy giảm chất lượng (Camera Degradation)
một cách nhân tạo, phục vụ quá trình huấn luyện và đánh giá các hệ thống
thị giác máy tính trong xe tự hành (Autonomous Driving).

Trong môi trường giao thông thực tế, hình ảnh thu được từ camera có thể
bị ảnh hưởng bởi nhiều yếu tố như điều kiện thời tiết, ánh sáng, bụi
bẩn, rung lắc hoặc các tác động vật lý lên ống kính. Những yếu tố này
làm giảm chất lượng hình ảnh và ảnh hưởng đến khả năng phát hiện, nhận
diện vật thể của hệ thống.

Đề tài hướng đến việc sử dụng Generative AI để tạo ra những hình ảnh suy
giảm có tính chân thực, đa dạng và có thể kiểm soát, qua đó mở rộng tập
dữ liệu huấn luyện mà không phụ thuộc hoàn toàn vào việc thu thập dữ
liệu thực tế.
## 2. Các dạng Camera Degradation
Nghiên cứu tập trung vào một số dạng suy giảm chất lượng hình ảnh phổ
biến:
- Blur: Hình ảnh bị mờ do chuyển động, rung lắc hoặc mất nét.
- Noise: Nhiễu xuất hiện trên ảnh, thường gặp trong điều kiện
  thiếu sáng hoặc do cảm biến.
- Low-light: Hình ảnh thiếu sáng, khiến vật thể khó quan sát.
- Glare: Lóa sáng do ánh nắng, đèn xe hoặc nguồn sáng mạnh.
- Fog: Sương mù làm giảm độ tương phản và tầm nhìn.
- Camera Occlusion: Một phần hoặc toàn bộ ống kính bị che khuất
  bởi bụi bẩn, nước, bùn hoặc vật thể khác.
## 3. Mục tiêu nghiên cứu
- Tìm hiểu các dạng Camera Degradation và ảnh hưởng của chúng đến hệ
  thống nhận diện trong xe tự hành.
- Nghiên cứu các mô hình Generative AI có khả năng tạo và biến đổi
  hình ảnh.
- Xây dựng phương pháp mô phỏng các điều kiện camera suy giảm chất
  lượng.
- Tạo bộ dữ liệu Synthetic Camera Degradation đa dạng, có nhãn
  tương ứng khi phù hợp.
- Đánh giá chất lượng dữ liệu tổng hợp và khả năng hỗ trợ huấn luyện
  mô hình Computer Vision.
## 4. Công nghệ và phương pháp dự kiến
Tìm hiểu, so sánh và thử nghiệm các hướng tiếp cận Generative AI phù
hợp, chẳng hạn:
- GAN (Generative Adversarial Networks): Học phân phối dữ liệu và
  tạo ảnh tổng hợp.
- Diffusion Models: Tạo hoặc biến đổi hình ảnh thông qua quá trình
  khử nhiễu nhiều bước.
- Image-to-Image Translation: Chuyển đổi ảnh đầu vào sang phiên
  bản có điều kiện suy giảm cụ thể.
Việc lựa chọn mô hình sẽ dựa trên chất lượng hình ảnh tạo ra, khả năng
điều khiển loại và mức độ suy giảm, chi phí tính toán và mức độ phù hợp
với dữ liệu xe tự hành.
## 5. Quy trình thực hiện dự kiến
### 5.1. Tìm hiểu bài toán: Nghiên cứu Camera Degradation, các nguyên
   nhân gây suy giảm và tác động đến hệ thống Computer Vision.
### 5.2. Khảo sát dữ liệu: Tìm hiểu các bộ dữ liệu ảnh giao thông và xác
   định dữ liệu đầu vào phù hợp.
### 5.3. Nghiên cứu mô hình: Khảo sát GAN, Diffusion Models và các phương
   pháp Image-to-Image Translation.
### 5.4. Thử nghiệm tạo ảnh: Xây dựng các thử nghiệm mô phỏng một hoặc
   nhiều dạng suy giảm hình ảnh.
### 5.5. Xây dựng Synthetic Dataset: Tổ chức ảnh tổng hợp, thông tin về
   loại suy giảm, mức độ suy giảm và nhãn cần thiết.
### 5.6. Đánh giá: Kiểm tra tính chân thực, tính đa dạng và mức độ hữu
   ích của dữ liệu tổng hợp đối với mô hình thị giác máy tính.
##6. Tiêu chí đánh giá
- Visual Quality: Chất lượng hình ảnh và mức độ tự nhiên của suy
  giảm.
- Diversity: Mức độ đa dạng về bối cảnh, vật thể và điều kiện suy
  giảm.
- Controllability: Khả năng kiểm soát loại và mức độ suy giảm.
- Label Consistency: Tính nhất quán của nhãn sau khi tạo hoặc biến
  đổi ảnh.
- Downstream Performance: Mức độ cải thiện khả năng huấn luyện và
  đánh giá mô hình Computer Vision khi sử dụng dữ liệu tổng hợp.
## 7. Kết quả kỳ vọng
- Có báo cáo tổng quan về Camera Degradation và các phương pháp tạo dữ
  liệu tổng hợp bằng Generative AI.
- Có thử nghiệm một số phương pháp tạo hoặc biến đổi ảnh suy giảm.
- Xây dựng được quy trình tạo dữ liệu Synthetic Camera Degradation.
- Tạo được tập dữ liệu ảnh tổng hợp có tổ chức và thông tin nhãn phù
  hợp.
- Có kết quả đánh giá chất lượng dữ liệu và khả năng ứng dụng trong
  bài toán xe tự hành.
## 8. Định hướng công việc
Tìm hiểu Camera Degradation → Nghiên cứu Generative AI → Thử nghiệm
tạo ảnh suy giảm → Xây dựng Synthetic Dataset → Đánh giá chất lượng dữ
liệu.
