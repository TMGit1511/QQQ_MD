Cuốn sách **"Markov Chain Monte Carlo: Stochastic Simulation for Bayesian Inference"** (xuất bản năm 2006, tái bản lần 2) của tác giả **Dani Gamerman** và **Hedibert F. Lopes** tập trung vào cơ sở lý thuyết và phương pháp mô phỏng ngẫu nhiên MCMC (Markov Chain Monte Carlo) phục vụ cho suy luận thống kê Bayes (Bayesian inference).

Dưới đây là tóm tắt nội dung chính theo cấu trúc 7 chương của tài liệu:

### 1. Introduction (Giới thiệu) & Stochastic Simulation (Mô phỏng ngẫu nhiên)

* **Tổng quan suy luận Bayes & MCMC:** Giới thiệu ngắn gọn các khái niệm và vai trò của MCMC trong tính toán thống kê Bayes.
* **Sinh đại lượng ngẫu nhiên rời rạc & liên tục:** Các kỹ thuật lấy mẫu từ các phân phối tiêu chuẩn (Bernoulli, Binomial, Poisson, Normal, Beta, Gamma,...), sử dụng biến đổi tích phân xác suất và phương pháp hỗn hợp (mixture methods).
* **Sinh vector và ma trận ngẫu nhiên:** Phương pháp lấy mẫu phân phối chuẩn đa biến, phân phối Wishart và phân phối Student’s t.
* **Phương pháp Tái lấy mẫu (Resampling methods):** Phương pháp loại trừ (Rejection method) và lấy mẫu lại có trọng số.

### 2. Bayesian Inference (Suy luận Bayes)

* **Định lý Bayes:** Phân phối tiền định (prior), phân phối hậu định (posterior) và phân phối dự báo (predictive).
* **Phân phối liên hợp (Conjugate distributions):** Ứng dụng trong họ phân phối lũy thừa (exponential family) và các mô hình hồi quy.
* **Các mô hình mở rộng:** Mô hình suy luận chuỗi/động (dynamic/sequential models), mô hình không gian (spatial models) và so sánh mô hình (model comparison).

### 3. Approximate Methods of Inference (Các phương pháp xấp xỉ suy luận)

* **Xấp xỉ tiệm cận:** Phương pháp xấp xỉ Chuẩn (Normal approximation), xấp xỉ Laplace tiêu chuẩn và Laplace dạng lũy thừa.
* **Tích phân số:** Xấp xỉ Cầu Gauss (Gaussian quadrature) và tích phân Monte Carlo tiêu chuẩn.
* **Mô phỏng ngẫu nhiên cho Bayes:** Giải bài toán Bayes qua phương pháp loại trừ và tái lấy mẫu trọng số.

### 4. Markov Chains (Chuỗi Markov)

* **Nền tảng chuỗi Markov:** Định nghĩa, ma trận xác suất chuyển trạng thái, phân tích không gian trạng thái.
* **Chuỗi Markov không gian liên tục:** Toán tử chuyển (transition kernels), tính dừng (stationarity) và các định lý giới hạn.
* **Tăng cường dữ liệu (Data augmentation):** Lấy mẫu thế (substitution sampling).

### 5. Gibbs Sampling (Thuật toán lấy mẫu Gibbs)

* **Định nghĩa & Tính chất:** Cơ chế cập nhật từng thành phần thông qua các phân phối điều kiện đầy đủ (full conditional distributions).
* **Ứng dụng:** Áp dụng cho các mô hình phân cấp (hierarchical models), phân tích chuỗi thời gian (time series), xử lý nhiều chuỗi chạy song song (multiple chains) và đánh giá độ hội tụ.

### 6. Metropolis-Hastings Algorithms (Thuật toán Metropolis-Hastings)

* **Nguyên lý chính:** Xây dựng cơ chế đề xuất (proposal distribution) và tỷ lệ chấp nhận (acceptance rate) để mẫu thu được hội tụ về phân phối mục tiêu.
* **Các trường hợp đặc biệt:** Chuỗi đối xứng (Symmetric chains), Chuỗi bước nhảy ngẫu nhiên (Random walk chains), Chuỗi độc lập (Independence chains).
* **Thuật toán lai (Hybrid algorithms):** Kết hợp chuyển đổi từng thành phần (componentwise transitions) giữa Gibbs và Metropolis-Hastings.

### 7. Further Topics in MCMC (Các chủ đề nâng cao trong MCMC)

* **Đánh giá độ thích hợp của mô hình:** Khả phong dự báo (predictive likelihood) và Tiêu chuẩn thông tin độ lệch (Deviance Information Criterion - DIC).
* **Lựa chọn mô hình & Không gian tham số thay đổi:** MCMC trên siêu mô hình (supermodels), thuật toán Carlin-Chib, và thuật toán RJMCMC (Reversible Jump MCMC) cho các không gian có số chiều biến đổi.
* **Tăng tốc độ hội tụ:** Điều chỉnh chuỗi, biến phụ trợ (auxiliary variables) và thuật toán Slice Sampler.