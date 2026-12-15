# Kiểm định giả thuyết bội trong backtest

**Ý chính:** một backtest đơn lẻ là một phép kiểm định. Nhưng khi bạn thử $N$ chiến lược rồi chọn cái tốt nhất, bạn đã làm $N$ phép kiểm định (kiểm định bội) và chỉ báo cáo giá trị cực đại. Thống kê của giá trị cực đại **không** có phân phối giống thống kê của một phép kiểm định đơn lẻ.

## 1. Định nghĩa

**Một backtest là một kiểm định.** Với Sharpe ratio $\widehat{SR}$ ước lượng từ $T$ kỳ:

$$H_0:\; SR=0 \quad\text{so với}\quad H_1:\; SR>0 .$$

Khi lợi suất xấp xỉ i.i.d. chuẩn, $\operatorname{Var}(\widehat{SR})\approx\frac{1+SR^2/2}{T}$, nên dưới $H_0$ ta có $\widehat{SR}\sim\mathcal N\!\big(0,\tfrac1T\big)$ (đơn vị cùng kỳ với $T$).

**Hai thước đo sai lầm khi kiểm định $m$ giả thuyết.** Gọi $V$ là số dương tính giả và $R$ là tổng số bác bỏ:

$$\text{FWER}=\Pr(V\ge 1),\qquad \text{FDR}=\mathbb E\!\left[\frac{V}{\max(R,1)}\right].$$

| Phương pháp | Kiểm soát | Quy tắc bác bỏ |
|---|---|---|
| Bonferroni | FWER | $p_i\le \alpha/m$ |
| Holm | FWER | Sắp xếp $p_{(1)}\le\cdots\le p_{(m)}$, bác bỏ từ nhỏ nhất tới khi gặp $p_{(i)}>\frac{\alpha}{m-i+1}$ |
| Benjamini–Hochberg | FDR | Bác bỏ mọi $p_{(i)}$ với $i\le\max\{j:\,p_{(j)}\le \tfrac{j}{m}\alpha\}$ |

Holm mạnh hơn Bonferroni mà vẫn giữ FWER, nên không có lý do dùng Bonferroni thuần khi tự cài đặt.

## 2. Ví dụ minh họa: tín hiệu thuần nhiễu

**Ví dụ 1 (xác suất).** Thử $N=100$ chiến lược **không có alpha thật**, mỗi cái kiểm định ở mức $\alpha=0.05$:

$$\Pr(\text{ít nhất một chiến lược "có ý nghĩa"})=1-0.95^{100}\approx 0.994 .$$

Kỳ vọng có $100\times0.05=5$ chiến lược dương tính giả. Ngưỡng Bonferroni tương ứng là $p\le 0.0005$.

**Ví dụ 2 (Sharpe).** Giả sử $T=5$ năm, $SR$ tính theo năm, nên độ lệch chuẩn của $\widehat{SR}$ dưới $H_0$ là $1/\sqrt5\approx0.447$. Với $N$ phép thử độc lập, giá trị cực đại kỳ vọng của $N$ biến $\mathcal N(0,1)$ xấp xỉ (Bailey & López de Prado):

$$\mathbb E[\max_n Z_n]\approx(1-\gamma)\,\Phi^{-1}\!\Big(1-\tfrac1N\Big)+\gamma\,\Phi^{-1}\!\Big(1-\tfrac1{Ne}\Big),\quad \gamma\approx0.5772 .$$

Với $N=100$: $0.4228\times2.326+0.5772\times2.68\approx2.53$, nên

$$\mathbb E[\max\widehat{SR}]\approx 2.53\times0.447\approx 1.13 .$$

Nghĩa là chỉ cần thử 100 biến thể trên 5 năm dữ liệu, bạn **kỳ vọng** thấy một chiến lược có Sharpe khoảng $1.1$ dù **không có kỹ năng gì**. Một $\widehat{SR}\approx1.1$ đứng riêng trông rất ấn tượng, nhưng nó chỉ là mức nhiễu mong đợi của việc tìm kiếm.

## 3. Công cụ trong AFML

**Deflated Sharpe Ratio (DSR).** Thay vì so $\widehat{SR}$ với 0, so với ngưỡng đã "phồng lên" theo số lần thử:

$$SR_0=\sqrt{\operatorname{Var}\big(\{\widehat{SR}_n\}\big)}\left[(1-\gamma)\Phi^{-1}\!\Big(1-\tfrac1N\Big)+\gamma\Phi^{-1}\!\Big(1-\tfrac1{Ne}\Big)\right],$$

$$\text{DSR}=\Phi\!\left(\frac{(\widehat{SR}-SR_0)\sqrt{T-1}}{\sqrt{1-\hat\gamma_3\widehat{SR}+\frac{\hat\gamma_4-1}{4}\widehat{SR}^2}}\right),$$

với $\hat\gamma_3,\hat\gamma_4$ là độ lệch và độ nhọn của lợi suất ($\widehat{SR}$ ở đây tính theo kỳ, không theo năm). DSR hiệu chỉnh đồng thời **hai** nguồn thiên lệch: số lần thử $N$ và phân phối lợi suất không chuẩn (lệch, đuôi dày), vì lợi suất chiến lược hiếm khi chuẩn.

**Probability of Backtest Overfitting (PBO).** Đo xác suất mô hình tốt nhất trong mẫu lại nằm dưới trung vị ngoài mẫu, ước lượng bằng combinatorially symmetric cross-validation (Bailey–Borwein–López de Prado–Zhu). Cách này không cần giả định phân phối.

## 4. Liên kết đại số tuyến tính: số phép thử hiệu dụng

Các biến thể chiến lược thường **tương quan mạnh**, nên $N$ thật sự lớn hơn số phép thử độc lập. Dùng $N$ thô khiến Bonferroni và DSR quá bảo thủ. Một cách hình dung: gọi $C$ là ma trận tương quan lợi suất của $N$ chiến lược, với các trị riêng $\lambda_1\ge\cdots\ge\lambda_N$ và $\sum_i\lambda_i=N$. Số phép thử hiệu dụng có thể xấp xỉ bằng tỉ số tham gia (participation ratio):

$$N_{\text{eff}}=\frac{(\operatorname{tr}C)^2}{\operatorname{tr}(C^2)}=\frac{N^2}{\sum_i\lambda_i^2}.$$

Nếu mọi chiến lược độc lập ($C=I$) thì $N_{\text{eff}}=N$. Nếu chúng giống hệt nhau ($\lambda_1=N$, còn lại 0) thì $N_{\text{eff}}=1$. Đây là heuristic của tôi để dễ nắm ý, còn AFML dùng **phân cụm** (ONC) để ước lượng số cụm độc lập làm $N$ trong DSR. Điểm chung là cùng dựa vào cấu trúc phổ hoặc cấu trúc cụm của $C$, giống cách bạn đã gặp ở PCA và HRP.

## 5. Tổng hợp: chọn công cụ nào

| Tình huống | Công cụ | Lưu ý |
|---|---|---|
| Cần kết luận "có alpha thật" cho **một** chiến lược được chọn từ nhiều ứng viên | DSR, hoặc Holm trên các $p$-value | Phải biết (hoặc ước lượng) $N$ |
| Sàng lọc nhiều tín hiệu, chấp nhận một ít dương tính giả | Benjamini–Hochberg (FDR) | Hợp lý khi bước sau còn kiểm chứng lại |
| Đánh giá quy trình nghiên cứu nói chung | PBO | Cần ma trận lợi suất của mọi biến thể đã thử |
| Các phép thử tương quan mạnh | $N_{\text{eff}}$ hoặc phân cụm | Tránh hiệu chỉnh quá tay |

## 6. Giới hạn và lưu ý thực tế

1. **Đếm đủ số lần thử là điều khó nhất.** Mỗi lần chỉnh tham số, đổi đặc trưng, đổi cửa sổ đều là một phép thử. Chưa kể các ý tưởng đã loại bỏ trong đầu hoặc đọc trong tài liệu. Nên **ghi nhật ký mọi biến thể**, nếu không thì $N$ bị đánh giá thấp một cách hệ thống.
2. **Các giả định bị vi phạm.** Công thức $\operatorname{Var}(\widehat{SR})$ ở trên giả định i.i.d.; tự tương quan và phương sai thay đổi làm sai số tiêu chuẩn lớn hơn. Benjamini–Hochberg đảm bảo FDR khi các $p$-value độc lập hoặc phụ thuộc dương theo nghĩa nhất định, không phải mọi cấu trúc phụ thuộc.
3. **Hiệu chỉnh thống kê không thay được dữ liệu mới.** Dù có DSR, quy trình đáng tin hơn vẫn là giữ một tập kiểm tra **chưa từng chạm** tới, hoặc dùng walk-forward và CPCV kèm purging/embargo.
4. **Ngưỡng cao hơn trong thực nghiệm.** Harvey, Liu và Zhu (2016) đề xuất ngưỡng $t$ khoảng 3 thay vì 2 cho nghiên cứu nhân tố, dựa trên chính ý tưởng này.

Nếu bạn muốn, tôi có thể soạn một bài thực hành nhỏ: mô phỏng $N$ chiến lược thuần nhiễu trên dữ liệu ngẫu nhiên, tính $E[\max \widehat{SR}]$ thực nghiệm so với công thức, rồi áp dụng Holm, BH và DSR để thấy từng cách "lọc" được bao nhiêu chiến lược.

# Ứng dụng 

Trong giao dịch định lượng (và nghiên cứu dữ liệu nói chung), **kiểm định giả thuyết bội (Multiple Testing)** được dùng để trả lời một câu hỏi thực tế: **"Kết quả tốt đẹp tôi vừa tìm thấy là do chiến lược có lợi thế thật (alpha), hay chỉ là ăn may vì tôi đã thử quá nhiều lần?"**

Khi bạn chạy 100 biến thể tham số của một thuật toán giao dịch và chọn ra biến thể có Sharpe ratio cao nhất để đưa vào chạy thật, xác suất gặp may sẽ tăng vọt. Kiểm định bội cung cấp bộ công cụ để **"trừ hao" sự ăn may** đó trước khi bạn xuống tiền.

---

### Các ứng dụng thực tế chính (theo ngữ cảnh trong notebook)

1. **Chống "tự lừa dối" khi tối ưu tham số backtest (Deflated Sharpe Ratio - DSR)**
* **Vấn đề:** Một chiến lược thuần nhiễu (tung đồng xu) nếu thử đủ 100 lần trên dữ liệu 5 năm vẫn có thể vô tình cho ra Sharpe ratio khoảng $1.1$. Nếu dùng thước đo thông thường, bạn sẽ tưởng mình tìm ra "chén thánh".
* **Ứng dụng:** DSR hạ thấp điểm Sharpe của chiến lược tốt nhất dựa trên **tổng số lần bạn đã thử ($N$)** và **độ lệch/đuôi dày của lợi suất**. Chỉ khi vượt qua ngưỡng đã trừ hao này, chiến lược mới được coi là có tín hiệu thật.


2. **Sàng lọc hàng loạt tín hiệu/nhân tố (Factor Mining) bằng Benjamini–Hochberg (FDR)**
* **Vấn đề:** Khi quét 500 chỉ báo kỹ thuật hoặc đặc trưng dữ liệu cùng lúc để tìm những biến có khả năng dự đoán giá, một số biến sẽ lọt qua vòng kiểm định chỉ vì ngẫu nhiên.
* **Ứng dụng:** Phương pháp kiểm soát tỷ lệ phát hiện sai (FDR) giúp bạn lọc ra một danh sách rút gọn các tín hiệu tiềm năng mà vẫn khống chế được tỷ lệ "hàng giả" (ví dụ: chấp nhận tối đa 5% trong số các tín hiệu được chọn là nhiễu) trước khi đưa vào bước kiểm chứng tiếp theo.


3. **Chấm điểm độ tin cậy của toàn bộ quy trình nghiên cứu (PBO)**
* **Vấn đề:** Đôi khi không chỉ một tham số, mà cả cách bạn thiết kế mô hình bị học vẹt (overfitting) vào dữ liệu quá khứ.
* **Ứng dụng:** **Probability of Backtest Overfitting (PBO)** chia dữ liệu thành nhiều tổ hợp trong mẫu (in-sample) và ngoài mẫu (out-of-sample) để đo xem: *"Mô hình đứng đầu khi backtest có bao nhiêu phần trăm khả năng lại rớt xuống dưới mức trung bình khi chạy ngoài thực tế?"* Nếu PBO cao, toàn bộ quy trình chọn mô hình đang bị overfitting.


4. **Tránh phạt oan các chiến lược giống nhau (Số phép thử hiệu dụng $N_{\text{eff}}$ / Phân cụm ONC)**
* **Vấn đề:** Nếu bạn thử đường trung bình động 20 ngày và 21 ngày, hai chiến lược này gần như giống hệt nhau chứ không phải 2 lần thử độc lập hoàn toàn. Nếu đếm là $N = 2$ rồi chia đôi ngưỡng chuẩn, bạn đang tự làm khó mình quá mức.
* **Ứng dụng:** Dùng ma trận tương quan lợi suất (qua trị riêng hoặc phân cụm) để quy đổi 100 biến thể có tương quan cao về đúng số lượng chiến lược thực sự độc lập (ví dụ chỉ tương đương $N_{\text{eff}} = 12$ phép thử), giúp việc đánh giá công bằng hơn.



---

# Ứng dụng 2 

# Các ứng dụng thực tế khác của kiểm định bội trong backtest

Bốn mục trong ảnh (DSR, BH, PBO, $N_{\text{eff}}$) là các công cụ cốt lõi. Dưới đây là các tình huống khác mà cùng một ý tưởng xuất hiện, kèm công cụ phù hợp.

## 1. Chọn tham số và quy tắc giao dịch (data snooping)

**Vấn đề.** Bạn quét lưới tham số (cửa sổ, ngưỡng, độ trễ) rồi chọn tổ hợp tốt nhất. Đây là bài toán kiểm định $H_0:\ \max_k \mu_k\le 0$, trong đó $\mu_k$ là kỳ vọng lợi suất vượt trội của chiến lược $k$.

**Công cụ.** Các kiểm định bootstrap thiết kế riêng cho bài toán này:

| Phương pháp | Ý tưởng |
|---|---|
| White's Reality Check (2000) | Bootstrap phân phối của $\max_k \sqrt{T}\,\bar d_k$ dưới $H_0$ |
| Hansen's SPA (2005) | Cải tiến Reality Check, ít nhạy với các chiến lược kém hiển nhiên |
| Romano–Wolf stepdown | Kiểm soát FWER và cho biết **những** chiến lược nào đáng kể, không chỉ cái tốt nhất |

Ưu điểm so với Bonferroni là chúng **tự tính tương quan** giữa các chiến lược qua bootstrap (nên dùng block bootstrap với chuỗi thời gian), không cần ước lượng $N_{\text{eff}}$ thủ công.

## 2. Độ dài backtest tối thiểu (Minimum Backtest Length)

**Định nghĩa.** Với $N$ phép thử và dữ liệu $T$ năm, Sharpe cực đại do nhiễu thuần có cỡ $\sqrt{2\ln N / T}$ (xấp xỉ cận trên của $\mathbb E[\max \widehat{SR}]$). Để Sharpe mục tiêu $SR^*$ vượt mức nhiễu này cần

$$T \gtrsim \frac{2\ln N}{(SR^*)^2}.$$

**Ví dụ.** Thử $N=100$ biến thể, muốn tin một Sharpe thật là $1$: $T\gtrsim 2\ln100\approx 9.2$ năm. Nếu chỉ có 5 năm dữ liệu, mức nhiễu kỳ vọng là $\sqrt{9.21/5}\approx1.36$, cao hơn cả Sharpe mục tiêu. (Cận này thô hơn công thức chính xác tôi dùng ở bài trước, nên cho giá trị lớn hơn $1.13$.)

**Ứng dụng.** Trước khi nghiên cứu, hãy tính **ngân sách số lần thử** mà độ dài dữ liệu cho phép. Đây là cách dùng kiểm định bội ở giai đoạn *thiết kế* chứ không chỉ *kiểm tra sau*.

## 3. Quét tín hiệu theo thời gian trong ngày, theo kỳ hạn, theo strike

Với dữ liệu ES/NQ và quyền chọn, số giả thuyết nảy sinh rất nhanh: 390 phút trong phiên, nhiều kỳ hạn, nhiều mức moneyness, nhiều chân thời gian nắm giữ. Tìm "phút nào trong ngày có bất thường" chính là $m\approx390$ phép kiểm định.

**Ví dụ minh họa BH.** Có $m=5$ giá trị $p$ đã sắp xếp: $0.001,\ 0.012,\ 0.018,\ 0.041,\ 0.60$, mức $\alpha=0.05$.

| $i$ | $p_{(i)}$ | Bonferroni $\alpha/m=0.01$ | Holm $\alpha/(m-i+1)$ | BH $i\alpha/m$ |
|---|---|---|---|---|
| 1 | 0.001 | 0.01 ✓ | 0.0100 ✓ | 0.01 ✓ |
| 2 | 0.012 | 0.01 ✗ | 0.0125 ✓ | 0.02 ✓ |
| 3 | 0.018 | 0.01 ✗ | 0.0167 ✗ (dừng) | 0.03 ✓ |
| 4 | 0.041 | 0.01 ✗ | không xét | 0.04 ✗ |
| 5 | 0.60 | 0.01 ✗ | không xét | 0.05 ✗ |

Kết quả: Bonferroni giữ **1**, Holm giữ **2**, BH giữ **3** giả thuyết. Càng nới từ FWER sang FDR thì càng nhiều phát hiện, đổi lại chấp nhận một tỉ lệ dương tính giả trong danh sách. Cần chọn theo việc bước sau có kiểm chứng lại hay không.

## 4. Đánh giá nhà quản lý hoặc quỹ: bao nhiêu người thật sự có kỹ năng?

Barras–Scaillet–Wermers (2010) dùng FDR để ước lượng **tỉ lệ** quỹ có alpha thật trong cả một tập quỹ. Ý tưởng: dưới $H_0$ các $p$-value phân phối đều trên $[0,1]$, nên tỉ lệ $p$-value rất lớn cho biết ước lượng $\hat\pi_0$ (tỉ lệ giả thuyết không). Phần còn lại $1-\hat\pi_0$ là tỉ lệ có tín hiệu. Cùng logic dùng được cho việc đánh giá một **tập chiến lược** trong danh mục của bạn: trong 50 chiến lược đang chạy, ước lượng bao nhiêu cái thật sự có alpha.

## 5. Khám phá nhân tố (factor zoo)

Harvey–Liu–Zhu (2016) chỉ ra rằng với hàng trăm nhân tố đã công bố, ngưỡng $|t|>2$ không còn đủ, và đề xuất $|t|\gtrsim3$. Hướng mới hơn dùng chọn biến có kiểm soát (ví dụ double-selection Lasso của Feng–Giglio–Xiu) để xét nhân tố mới **sau khi** điều kiện hóa theo các nhân tố đã biết. Điều này nối với Chương 6 ISLP: Lasso vừa chọn biến vừa là cách đối phó với số biến lớn.

## 6. Độ quan trọng đặc trưng trong ML (AFML ch. 8)

Mỗi đặc trưng có một điểm quan trọng (MDI/MDA). "Đặc trưng nào quan trọng thật" cũng là $m$ phép kiểm định. Cách làm: hoán vị nhãn hoặc dùng đặc trưng nhiễu ngẫu nhiên (kiểu Boruta) để dựng phân phối null, rồi so điểm thật với nó, sau đó hiệu chỉnh bội. Nếu không hiệu chỉnh, một vài đặc trưng nhiễu sẽ lọt vào danh sách "quan trọng".

## 7. Giám sát chiến lược đang chạy (theo dõi suy giảm alpha)

Với một danh mục nhiều chiến lược, mỗi tuần bạn kiểm tra "chiến lược này còn hoạt động không". Làm lặp lại theo thời gian và trên nhiều chiến lược sẽ phát sinh cảnh báo giả liên tục.

| Mục tiêu | Công cụ |
|---|---|
| Phát hiện thay đổi sớm trên một chiến lược | Kiểm định tuần tự (SPRT, CUSUM) |
| Nhiều chiến lược cùng lúc | FDR trên cảnh báo |
| Giảm cảnh báo giả khi $p$-value được xem nhiều lần | Ngưỡng tuần tự (alpha-spending) |

Điểm khác biệt so với các mục trên: ở đây "bội" đến từ **thời gian** (xem nhiều lần), không chỉ từ nhiều giả thuyết.

## 8. Phân tích theo lát cắt: thị trường con, giai đoạn, chế độ

Khi chiến lược không hiệu quả trên toàn mẫu, rất dễ chia nhỏ ("chỉ hiệu quả khi VIX cao", "chỉ vào thứ Sáu") cho đến khi tìm thấy lát cắt "đẹp". Đây là vườn đường rẽ (garden of forking paths). Cách phòng: **đăng ký giả thuyết trước** (ghi lại các lát cắt định xét trước khi nhìn kết quả) và đếm mọi lát cắt đã xét vào $N$.

## 9. Tổng hợp

| Ứng dụng | Nguồn "bội" | Công cụ chính |
|---|---|---|
| Chọn tham số | Số tổ hợp tham số | Reality Check, SPA, Romano–Wolf |
| Thiết kế nghiên cứu | Ngân sách số lần thử | Minimum backtest length |
| Quét phút/kỳ hạn/strike | Số lát cắt dữ liệu | BH, Holm |
| Đánh giá tập quỹ/chiến lược | Số đơn vị được đánh giá | FDR kiểu Barras–Scaillet–Wermers |
| Factor zoo | Số nhân tố công bố | Ngưỡng $t\ge3$, double-selection |
| Importance trong ML | Số đặc trưng | Null bằng hoán vị, Boruta |
| Giám sát live | Số lần xem × số chiến lược | SPRT, CUSUM, FDR |
| Lát cắt thị trường/chế độ | Số cách chia | Đăng ký trước, đếm vào $N$ |

## Lưu ý

1. Benjamini–Hochberg đảm bảo FDR khi các $p$-value độc lập hoặc phụ thuộc dương. Với phụ thuộc bất kỳ có biến thể Benjamini–Yekutieli, bảo thủ hơn khoảng hệ số $\sum_{i=1}^m 1/i$.
2. Các kiểm định bootstrap trên chuỗi thời gian phải dùng **block bootstrap** (hoặc stationary bootstrap), nếu không tự tương quan sẽ làm $p$-value quá lạc quan.
3. Mọi công cụ này chỉ hiệu chỉnh cho những lần thử **bạn đã đếm**. Nhật ký thử nghiệm đầy đủ vẫn là yếu tố quyết định.

Nếu bạn muốn, tôi có thể viết mã Python minh họa mục 1 (Reality Check bằng stationary bootstrap) hoặc mục 3 (quét 390 phút với BH), áp dụng trên dữ liệu mô phỏng thuần nhiễu để thấy tỉ lệ dương tính giả trước và sau hiệu chỉnh.
