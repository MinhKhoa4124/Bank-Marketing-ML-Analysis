# KỊCH BẢN THUYẾT TRÌNH & BÁO CÁO BẢO VỆ CHI TIẾT
**Đề tài:** Phân tích & Tối ưu hóa Chiến dịch Tiếp thị Tiền gửi Có kỳ hạn (*Bank Term Deposit Marketing Optimization*)
**Tài liệu đi kèm:** `Bank_Marketing_Presentation.pptx` (19 slide)
**Người trình bày:** Nguyễn Minh Khoa — *X-Data Level 3 – Data Analyst*
**Ngày báo cáo:** 22/12/2026

> **Mục đích tài liệu:** Đây là tài liệu bổ trợ chi tiết cho file slide `Bank_Marketing_Presentation.pptx`. Mỗi slide đều có sẵn: **(1) Chỉ dẫn thao tác chỉ vào biểu đồ/bảng**, **(2) Lời thoại trình bày tự nhiên để học thuộc hoặc đọc theo**, và **(3) Ghi chú nắm sâu bản chất** để tự tin trả lời Ban giám khảo và Stakeholders.

---

## PHẦN A. HƯỚNG DẪN THUYẾT TRÌNH & PHÂN BỔ THỜI LƯỢNG (12–15 PHÚT)

| Khối nội dung | Slide | Thời lượng gợi ý | Trọng tâm cần truyền tải |
| :--- | :---: | :---: | :--- |
| **Mở đầu & Bối cảnh** | Slide 01 – 02 | ~1,5 phút | Bài toán kinh doanh, mục tiêu kép và lộ trình 4 giai đoạn |
| **Phần 1 • Discovery** | Slide 03 – 05 | ~2,5 phút | Quy mô dữ liệu, xử lý `pdays = -1 → NULL`, ngoại lệ IQR, lý do không dùng `SMOTE` & chọn `F1-Score` |
| **Phần 2 • Analyze (EDA)** | Slide 06 – 11 | ~4,5 phút | Chân dung đơn biến, quy luật chữ U 6 nhóm tuổi, áp lực nợ vay, giải mã Tháng 5 & điểm gãy cuộc gọi thứ 3 |
| **Phần 3 • Model Prediction** | Slide 12 – 16 | ~4,0 phút | Feature Engineering, `StandardScaler` chống Leakage, 6 mô hình `5-Fold CV`, `GridSearchCV` 288 tổ hợp, Confusion Matrix & Feature Importance |
| **Phần 4 • Suggestion & Kết** | Slide 17 – 19 | ~2,5 phút | Phân tầng Lead Scoring 3 nhóm, kế hoạch hành động trên 10.000 KH & 4 chiến lược dài hạn |

### 3 nguyên tắc vàng khi đứng thuyết trình
1. **Nói bằng ngôn ngữ kinh doanh trước, kỹ thuật sau:** Ban lãnh đạo/Stakeholders quan tâm *"Tiết kiệm được bao nhiêu cuộc gọi? Tăng tỷ lệ chốt lên bao nhiêu?"*, còn Ban giám khảo kỹ thuật quan tâm *"Có bị Data Leakage không? Có bị Overfitting không?"*. Kịch bản bên dưới đã đan xen sẵn cả hai góc nhìn.
2. **Đọc tiêu đề slide theo kiểu kết luận (Action Title):** Đừng đọc *"Slide này là biểu đồ tuổi"*, hãy đọc thẳng *"Dữ liệu cho thấy quy luật chữ U rõ nét: đỉnh chốt đơn nằm ở nhóm 65+ (80,2%) và 18–24 (73,4%)"*.
3. **Ngắt nhịp khi chỉ số liệu:** Ở các slide then chốt như **Slide 04** (`pdays = -1 → NULL`), **Slide 09** (Nghịch lý Tháng 5), **Slide 15** (ROI giảm `60,1%` cuộc gọi) và **Slide 17** (Tầng 1 chốt `83,4%`), hãy dừng 1–2 giây sau con số quan trọng để người nghe kịp tiếp thu.

---

## PHẦN B. KỊCH BẢN THUYẾT TRÌNH CHI TIẾT TỪNG SLIDE (SLIDE 01 → SLIDE 19)

---

### Slide 01 — Trang bìa
**Tiêu đề:** `PHÂN TÍCH & TỐI ƯU HÓA CHIẾN DỊCH TIẾP THỊ TIỀN GỬI CÓ KỲ HẠN`

* **Điểm nhấn thao tác:** Đứng thẳng, mỉm cười chào Hội đồng/Ban lãnh đạo, giữ ánh mắt bao quát khán phòng khoảng 3 giây rồi mở lời.
* **Lời thoại trình bày:**
  > "Kính thưa Ban giám khảo cùng quý anh chị Stakeholders. Em tên là Nguyễn Minh Khoa, học viên khóa X-Data Level 3 – Data Analyst. Hôm nay em xin phép trình bày báo cáo đồ án cuối khóa với đề tài: **Phân tích và Tối ưu hóa Chiến dịch Tiếp thị Tiền gửi Có kỳ hạn — Bank Term Deposit Marketing Optimization**.
  > Trong khoảng 12 đến 15 phút tới, em sẽ cùng quý anh chị đi tìm lời giải cho một bài toán rất thực tế của ngân hàng bán lẻ: làm sao phân tích lại chiến dịch gọi điện vừa qua, ứng dụng Machine Learning để dự báo đúng khách hàng tiềm năng, và đề xuất kế hoạch hành động giúp nâng cao tỷ lệ chuyển đổi nhưng vẫn tối ưu chi phí vận hành Telesales. Xin mời quý anh chị sang Slide tiếp theo để nắm bức tranh tổng quan."
* **Ghi chú nắm sâu:** Nếu hội đồng có nhiều người bên nghiệp vụ, nhấn mạnh cụm *"tối ưu chi phí nhân sự Telesales và nâng tỷ lệ huy động vốn"*.

---

### Slide 02 — Tổng quan dự án & Lộ trình 4 giai đoạn
**Tiêu đề:** `Bối cảnh kinh doanh & Lộ trình tối ưu hóa chiến dịch Telemarketing`

* **Điểm nhấn thao tác:** Chỉ lần lượt vào 2 thẻ phía trên (**Problem Statement** → **Business Goal**), sau đó lướt tay qua 4 ô lộ trình **01 → 04** ở nửa dưới slide.
* **Lời thoại trình bày:**
  > "Trước khi đi vào con số, em xin đặt rõ bài toán kinh doanh của chúng ta. Trong ngân hàng bán lẻ, **tiền gửi có kỳ hạn (Term Deposit)** là nguồn huy động vốn cốt lõi, thường được tiếp thị trực tiếp qua kênh **Outbound Telemarketing**. Tuy nhiên, cách làm cũ là **gọi điện đại trà** gây ra hai hệ quả lớn: tốn kém rất nhiều chi phí nhân sự, thời gian, và dễ làm phiền những khách hàng không có nhu cầu.
  >
  > Vì vậy, mục tiêu dự án gồm hai vế rõ ràng: thứ nhất là **phân tích hành vi** để trả lời *gọi ai, khi nào, qua kênh nào, và mấy lần là hợp lý*; thứ hai là **xây dựng mô hình Machine Learning** dự đoán khả năng gửi tiền (`deposit = 1/0`) để xếp tầng ưu tiên gọi cho chiến dịch tiếp theo.
  >
  > Báo cáo đi theo lộ trình 4 giai đoạn chuẩn: **01 Discovery** làm sạch dữ liệu; **02 Analyze (EDA)** khám phá quy luật và kiểm chứng giả thuyết; **03 Model Prediction** xây dựng, chống Overfit và tinh chỉnh mô hình; và **04 Suggestion** chuyển hóa kết quả thành kế hoạch hành động cụ thể. Chúng ta cùng bắt đầu với Phần 1 — Discovery."
* **Ghi chú nắm sâu:** Cách chia 4 giai đoạn giúp người nghe dù không rành kỹ thuật vẫn luôn biết mình đang đứng ở đâu nhờ thanh breadcrumb dưới đáy mỗi slide.

---

### Slide 03 — Phần 1 • Discovery: Cấu trúc dữ liệu
**Tiêu đề:** `Bộ dữ liệu gồm 11.162 khách hàng × 17 thuộc tính, 0 dòng trùng lặp`

* **Điểm nhấn thao tác:** Chỉ vào 3 thẻ KPI phía trên (**11.162** | **17** | **0 Null / 0 Trùng**), rồi quét qua 5 dòng của bảng nhóm nghiệp vụ và dòng ghi chú về `"unknown"` dưới cùng.
* **Lời thoại trình bày:**
  > "Về quy mô, bộ dữ liệu ghi nhận **11.162 lượt khách hàng** với **17 thuộc tính** — gồm 7 biến số, 9 biến phân loại và 1 biến mục tiêu là `deposit`. Kiểm tra kỹ thuật ban đầu cho thấy dữ liệu rất gọn gàng: **0 giá trị Null** và **0 dòng trùng lặp**.
  >
  > Để dễ phân tích nghiệp vụ, em gom 16 biến đầu vào thành 4 nhóm rõ ràng: **Nhân khẩu học** (`age, job, marital, education`), **Sức khỏe tài chính** (`balance, default, housing, loan`), **Tương tác chiến dịch hiện tại** (`contact, day, month, duration, campaign`) và **Lịch sử trước đây** (`pdays, previous, poutcome`). Biến mục tiêu là `deposit` — khách hàng có đăng ký gửi tiền có kỳ hạn (`yes`/`no`) hay không.
  >
  > Một điểm quan trọng em kiểm tra thêm là **các giá trị thiếu ẩn dưới dạng chữ `"unknown"`**: cụ thể `poutcome` có 8.326 dòng, `contact` có 2.346, `education` có 497 và `job` có 70 dòng. Thay vì xóa hoặc điền bừa giá trị phổ biến nhất, em **quyết định giữ `"unknown"` thành một nhóm riêng** — bởi vì nếu xóa sẽ mất gần 75% bộ dữ liệu, và như phần sau sẽ chứng minh, bản thân nhóm `contact = unknown` mang tín hiệu dự báo rất mạnh."
* **Ghi chú nắm sâu:** Bộ dữ liệu không có cột `customer_id` định danh riêng, nên ta kiểm tra trùng lặp trên toàn bộ các cột (`df.duplicated().sum() == 0`) và không có cột đơn giá trị (`nunique == 1`) nào cần bỏ.

---

### Slide 04 — Phần 1 • Discovery: Xử lý `pdays = -1 → NULL` & Ngoại lệ IQR
**Tiêu đề:** `Chuyển pdays = -1 sang NULL khôi phục phân phối thật & giữ ngoại lệ hành vi`

* **Điểm nhấn thao tác:** Chỉ vào bảng nhỏ **Chỉ số `pdays`** (trên trái), sau đó chỉ sang **biểu đồ Boxplot ô dưới bên phải** (`pdays sau NULL`) và chốt bằng bảng IQR bên trái.
* **Lời thoại trình bày:**
  > "Ở bước làm sạch sâu hơn, em phát hiện một bẫy dữ liệu rất quan trọng ở cột `pdays` — số ngày kể từ lần liên hệ trước. Có tới **8.324 khách hàng (chiếm 74,6%)** mang giá trị **`-1`**. Con số `-1` này **không phải lỗi nhập liệu** hay âm 1 ngày, mà là **mã quy ước** cho biết khách hàng đó chưa từng được gọi trước đây.
  >
  > Theo gợi ý của thầy, em xử lý theo đúng 2 bước an toàn: **đầu tiên tạo trước biến cờ `was_contacted_before` (1 = khách cũ, 0 = khách mới)** để không mất thông tin, **sau đó mới đổi `-1` thành `NULL` (`NaN`)**. Nhờ bước này, như anh chị thấy trên bảng so sánh, ba chỉ số đã trở về đúng sự thật:
  > - Trung bình `pdays` từ **51,3 ngày** (bị kéo tụt giả tạo) trở về **204,8 ngày** (tức khách cũ trung bình hơn 6 tháng mới được gọi lại).
  > - Ngoại lệ theo quy tắc `1.5 × IQR` giảm từ **2.750 ca gắn nhầm** xuống chỉ còn **32 khách hàng (1,13%)** — những người lâu hơn 1,5 năm chưa liên hệ.
  > - Quan trọng nhất: hệ số tương quan với `deposit` từ **+0,152 (ảo)** đã lật về **-0,144 (đúng bản chất)** — tức càng gọi lại sớm thì càng dễ chốt.
  >
  > Với các biến số còn lại (`age`, `balance`, `campaign`, `previous`), em giữ nguyên toàn bộ các điểm ngoại lệ vì đây là **hành vi thực tế** như khách hưu trí 75–95 tuổi, khách giàu có số dư tới 81.204 EUR hoặc khách âm tài khoản; nếu xóa sẽ làm mất chính phân khúc có tỷ lệ gửi tiền cao nhất."
* **Ghi chú nắm sâu:** Đối chiếu chéo `crosstab` xác nhận 100% khách có `pdays = NULL` (8.324 người) đều có `previous = 0` và `poutcome = unknown`. Giá trị `previous = 0` vẫn giữ nguyên vì "0 lần gọi" là số đếm hợp lệ, khác với `pdays = -1`.

---

### Slide 05 — Phần 1 • Discovery: Biến mục tiêu, Không dùng SMOTE & Chọn `F1-Score`
**Tiêu đề:** `Nhãn mục tiêu cân bằng tự nhiên (47.38% Yes) — Không cần SMOTE, chọn F1-Score`

* **Điểm nhấn thao tác:** Chỉ vào cặp biểu đồ Bar + Donut ở giữa, sau đó điểm nhanh 3 thẻ bên dưới từ trái sang phải.
* **Lời thoại trình bày:**
  > "Tiếp theo, em kiểm tra phân bố biến mục tiêu `deposit` để định hướng cho phần mô hình hóa. Trên biểu đồ, ta thấy có **5.289 khách hàng đồng ý gửi (`47,38%`)** so với **5.873 khách hàng từ chối (`52,62%`)** — tỷ lệ gần như cân bằng **`1 : 1,11`**. Em cũng lưu ý một điểm thực tế rằng tỷ lệ chuyển đổi ngoài đời thường thấp hơn nhiều, nên bộ dữ liệu này phù hợp nhất để **so sánh hiệu quả giữa các phân khúc** và huấn luyện mô hình phân loại.
  >
  > Từ phát hiện cân bằng này, em đưa ra **2 quyết định kỹ thuật quan trọng**:
  > - Thứ nhất, **chủ động không áp dụng SMOTE**. SMOTE sinh mẫu giả bằng nội suy tuyến tính, chỉ phát huy tác dụng khi dữ liệu mất cân bằng nặng (từ 80/20 trở lên). Ở tỷ lệ 47/53, dùng SMOTE hầu như không tăng hiệu quả mà còn dễ tạo ra giá trị giả phi thực tế trên các cột One-Hot.
  > - Thứ hai, chọn **`F1-Score` làm thước đo chính** để đánh giá mô hình — vì nó cân bằng trực tiếp giữa **Precision** (gọi đúng người, giảm chi phí gọi nhầm) và **Recall** (không bỏ sót khách hàng tiềm năng), đi kèm theo dõi `Accuracy` và `Confusion Matrix`.
  >
  > Xong bước Discovery, chúng ta bước sang Phần 2 — Analyze để xem bức tranh khách hàng thực tế đang như thế nào."
* **Ghi chú nắm sâu:** Nếu hội đồng hỏi *"Sao vẫn thấy import `imblearn` ở đầu notebook?"*, trả lời tự tin: *"Nhóm chủ động chuẩn bị sẵn bộ công cụ xử lý mất cân bằng, nhưng sau khi EDA thấy nhãn cân bằng 47/53 thì quyết định không dùng SMOTE dựa trên bằng chứng dữ liệu thay vì áp dụng máy móc."*

---

### Slide 06 — Phần 2 • Analyze (EDA): Chân dung Đơn biến (Univariate)
**Tiêu đề:** `Chân dung tệp gọi (Univariate): 82.5% tuổi 25–54, 47.3% nợ nhà & 63.4% mùa hè`

* **Điểm nhấn thao tác:** Chỉ lần lượt 4 góc của lưới biểu đồ `2 × 2` bên trái (nhóm tuổi → Top 6 nghề → áp lực nợ → tháng gọi), rồi chốt câu hỏi mở bên dưới.
* **Lời thoại trình bày:**
  > "Trước khi hỏi *ai sẽ gửi tiết kiệm*, em thực hiện **Phân tích Đơn biến (Univariate)** để hiểu rõ tệp khách hàng mà ngân hàng đang tiếp cận gồm những ai.
  > - Nhìn vào độ tuổi và nghề nghiệp: tuổi trung bình là **41 tuổi** (trung vị 39). Có tới **82,5% danh sách** tập trung ở nhóm đi làm **25–54 tuổi**, trong khi hai nhóm **18–24** và **65+** chỉ chiếm vỏn vẹn **6,3%**. Bốn nghề nghiệp chính đứng đầu là `management` (23,0%), `blue-collar`, `technician` và `admin.` chiếm **68,7%** tổng tệp.
  > - Nhìn vào tài chính: số dư trung bình là **1.528 EUR**, nhưng **một nửa khách hàng thực tế chỉ có từ 550 EUR trở xuống** (do một số ít khách rất giàu kéo trung bình lên), và **13,1%** đang có số dư âm hoặc bằng 0. Đặc biệt, gần một nửa tệp gọi (**47,3%**) đang gánh khoản **vay mua nhà**, **13,1%** vay tiêu dùng cá nhân.
  > - Về vận hành: **74,6%** là khách hàng mới (gọi lạnh), **21,0%** không ghi nhận rõ kênh liên lạc (`unknown`), và tới **63,4%** tổng cuộc gọi bị dồn vào 4 tháng mùa hè **`may – aug`**.
  >
  > Nhìn vào bức tranh này, một câu hỏi lớn lập tức xuất hiện: **Ngân hàng đang dồn lực gọi nhóm 25–54 tuổi, nợ mua nhà, gọi lạnh vào mùa hè — vậy liệu đây có thực sự là nhóm dễ gửi tiết kiệm nhất hay không?** Xin mời anh chị xem câu trả lời ở Slide tiếp theo."
* **Ghi chú nắm sâu:** Cặp tương phản *Univariate (nơi ngân hàng dồn lực)* vs *Bivariate (nơi thực sự sinh kết quả)* chính là mạch kể chuyện (storytelling) đắt giá nhất của toàn bài.

---

### Slide 07 — Phần 2 • Analyze (EDA): Quy luật chữ U theo Vòng đời tài chính & Nghề nghiệp
**Tiêu đề:** `Quy luật chữ U theo Vòng đời: Đỉnh chốt ở Hưu trí 65+ (80.2%) & Trẻ 18–24 (73.4%)`

* **Điểm nhấn thao tác:** Dùng tay vẽ theo **đường chữ U** trên biểu đồ bên trái (từ cột `18–24` hạ xuống `35–54`, rồi vọt lên `65+`), sau đó chỉ sang các thanh màu xanh ngọc ở biểu đồ nghề nghiệp bên phải (`student`, `retired`).
* **Lời thoại trình bày:**
  > "Câu trả lời là **hoàn toàn ngược lại**. Em chia độ tuổi thành **6 nhóm theo Vòng đời tài chính** để không gộp quá rộng nhóm 30–44 tuổi, và đường tỷ lệ chuyển đổi lập tức hiện rõ **hình chữ U** so với mức trung bình chung **47,4%**:
  > - Nhóm trẻ **`18–24`** đạt **73,4%**;
  > - Giảm dần ở **`25–34`** (**48,9%**);
  > - Chạm đáy ở **`35–44`** (**41,7%**) và **`45–54`** (**41,9%**);
  > - Bật tăng trở lại ở tiền hưu trí **`55–64`** (**51,0%**);
  > - Và đạt đỉnh ở hưu trí **`65+`** với **80,2%**.
  >
  > Điều đáng tiếc là **50,0% tổng cuộc gọi** đang rơi đúng vào vùng trũng `35–54` tuổi (nơi khách hàng nặng gánh nhà cửa, con cái), còn hai nhóm chốt cao nhất (`18–24` và `65+`) lại chỉ chiếm **6,3%** danh sách.
  > Biểu đồ nghề nghiệp bên phải củng cố hoàn toàn quy luật đó: **`student` (74,7%)** và **`retired` (66,3%)** dẫn đầu, tiếp đến là `unemployed` (56,6%); còn nhóm **`blue-collar`** chỉ đạt **36,4%**. Ngoài ra, nhóm **độc thân (54,3%)** và trình độ **đại học `tertiary` (54,1%)** cũng dễ thuyết phục hơn."
* **Ghi chú nắm sâu:** Nếu bị hỏi *"Tại sao hệ số tương quan tuyến tính Pearson của tuổi gần bằng 0 mà vẫn nói tuổi quan trọng?"*, giải thích ngắn gọn: *"Vì Pearson chỉ đo đường thẳng, còn tuổi tác động theo hình chữ U — hai đầu cao triệt tiêu với khúc giữa thấp. Chia nhóm `age_group` mới lộ rõ tác động."*

---

### Slide 08 — Phần 2 • Analyze (EDA): Sức khỏe tài chính & Áp lực nợ vay
**Tiêu đề:** `Khách không vay mua nhà chuyển đổi cao hơn +20.4 điểm % (57.0% vs 36.6%)`

* **Điểm nhấn thao tác:** Chỉ vào cặp cột `housing=no` (xanh ngọc **57,0%**) vs `housing=yes` (đỏ **36,6%**) bên trái, rồi lướt sang 4 cột bậc số dư `balance`.
* **Lời thoại trình bày:**
  > "Sang yếu tố sức khỏe tài chính, quy luật cực kỳ dễ hiểu: **người đang phải trả nợ hàng tháng thì khó có tiền nhàn rỗi để gửi tiết kiệm**.
  > - Với **vay mua nhà (`housing`)**: nhóm không vay chốt tới **57,0%**, cao hơn nhóm đang vay (**36,6%**) tới **+20,4 điểm %**.
  > - Tương tự ở **vay cá nhân (`loan`)**: không vay đạt **49,5%**, trong khi đang vay chỉ **33,2%**. Nhóm có nợ xấu (`default = yes`) cũng chỉ chốt **31,0%**.
  > - Nhìn sang biểu đồ số dư **`balance`**: nhóm đồng ý gửi tiền có trung vị **733 EUR** (cao hơn **+77%** so với **414 EUR** ở nhóm từ chối). Khi chia làm 4 bậc, tỷ lệ chốt tăng đều đặn từ **34,3%** ở nhóm âm/rỗng (`≤ 0 EUR`) lên tới **57,5%** ở nhóm Top 25% số dư cao (`> 1.708 EUR`).
  >
  > Phát hiện rõ rệt này là cơ sở trực tiếp để ở Phần 3 em tạo biến đặc trưng mới **`has_any_loan`** — gộp tình trạng nợ vay để mô hình học nhanh hơn."
* **Ghi chú nắm sâu:** Cả 2 biến vay đều cho tín hiệu cùng chiều, nhưng ở Slide 06 ta thấy gần một nửa tệp gọi đang vay mua nhà (`47,3%`), nên việc loại lọc theo áp lực nợ vay có tác động tiết kiệm chi phí cực lớn.

---

### Slide 09 — Phần 2 • Analyze (Giả thuyết mùa vụ): Giải mã Nghịch lý Tháng 5
**Tiêu đề:** `Giải mã nghịch lý Tháng 5 (32.8%): Gọi đại trà vào tệp 84% nợ nhà & 50.1% thiếu kênh`

* **Điểm nhấn thao tác:** Chỉ biểu đồ trái (cột tháng 5 cao nhất, đường đỏ chạm đáy), sau đó chuyển ngay sang **vùng tô hồng Tháng 5** ở biểu đồ phải và bảng so sánh nhỏ ở góc dưới phải.
* **Lời thoại trình bày:**
  > "Đây là một trong những phát hiện thú vị nhất của bài phân tích: **Nghịch lý mùa vụ**. Ở biểu đồ bên trái, **Tháng 5** có lượng cuộc gọi cao nhất năm (**2.824 cuộc — 25,3%**) nhưng tỷ lệ chốt lại chạm đáy (**32,8%**). Ngược lại, **Tháng 3, 9, 10 và 12** gọi rất ít (**110 đến 392 cuộc**) nhưng tỷ lệ chốt vọt lên **82% đến 91%**.
  >
  > Em không dừng lại ở hiện tượng mà đặt giả thuyết kiểm chứng từ **cả bối cảnh bên ngoài lẫn dữ liệu bên trong**:
  > - **Về bối cảnh bên ngoài:** Theo nghiên cứu gốc của *Moro, Cortez & Rita (2014)*, bộ dữ liệu thu thập tại một ngân hàng bán lẻ Bồ Đào Nha giai đoạn **05/2008 – 11/2010** — đúng tâm điểm Khủng hoảng tài chính toàn cầu. Tháng 5/2008 là đợt ra quân **gọi đại trà** đầu tiên; sang 2009–2010, ngân hàng thu hẹp và chuyển sang gọi chọn lọc từng đợt ngắn.
  > - **Kiểm chứng ngay trên biểu đồ phải và bảng số liệu:** Danh sách gọi Tháng 5 thực sự có chất lượng rất kém — tới **84,0%** đang nợ mua nhà và **50,1%** không rõ kênh liên lạc (`unknown`). Trong khi đó, ở các tháng **`Mar, Sep, Oct, Dec`**, nợ nhà chỉ **18%–22%**, thiếu kênh chỉ **1%–5%** và khách cũ chiếm tới **36%–60%**.
  >
  > Vì vậy, bài học rút ra không phải là máy móc *'cứ dồn hết sang Tháng 12 là đạt 91%'*, mà là phải **chấm dứt gọi đại trà thiếu chọn lọc như Tháng 5**."
* **Ghi chú nắm sâu:** Đây là điểm rất hay để phòng bị câu hỏi *"Tháng 12 có phải do yếu tố nhân quả mùa lễ không?"* — ta chủ động chỉ ra đây là **Selection Bias** (khác biệt chất lượng tệp gọi) và sẽ đề xuất thử nghiệm mở rộng dần (A/B test) chứ không kết luận vội.

---

### Slide 10 — Phần 2 • Analyze (Vận hành): Kênh, Điểm gãy cuộc gọi thứ 3 & Loại biến rò rỉ
**Tiêu đề:** `Điểm gãy hiệu quả ở cuộc gọi thứ 3 (46.8% → 36.8%) & Kiểm soát biến rò rỉ`

* **Điểm nhấn thao tác:** Chỉ biểu đồ kênh (`cellular` vs `unknown`), chỉ cột `3 lần` → `5 lần` trên biểu đồ tần suất gọi, rồi nhấn mạnh thẻ đỏ số 2 bên phải (`duration & poutcome`).
* **Lời thoại trình bày:**
  > "Về hiệu quả vận hành, biểu đồ bên trái cho thấy **kênh điện thoại di động (`cellular`) đạt 54,3%**, cao hơn gấp đôi nhóm không rõ kênh **`unknown` (22,6%)**. Do đó, làm sạch danh bạ CRM trước chiến dịch là việc bắt buộc.
  >
  > Nhìn sang biểu đồ tần suất gọi — em tách chi tiết từ 1 đến hơn 5 lần để tìm đúng điểm gãy: gọi **1 lần** đạt cao nhất (**53,4%**), **2 lần (46,3%)**, đến **lần 3 vẫn giữ được 46,8%** (gần bằng mức trung bình chung 47,4%). Nhưng từ lần 4 (**41,1%**), sang **lần 5 tụt mạnh còn 36,8%** (mất tròn **10 điểm %** so với lần 3), và **trên 5 lần chỉ còn 29,2%**. Nghĩa là **điểm dừng tối ưu là tối đa 3 cuộc gọi mỗi khách hàng**.
  >
  > Cuối cùng, ở khung đỏ bên phải, em quyết định **loại bỏ 2 biến trước khi xây mô hình Machine Learning**:
  > - **`duration` (thời lượng cuộc gọi):** dù tương quan rất mạnh (`r = 0,45`, trung bình nhóm gửi 537 giây vs 223 giây), nhưng ta chỉ biết thời lượng *sau khi đã cúp máy*. Đưa vào mô hình sẽ gây **rò rỉ dữ liệu (Data Leakage)** — điểm cao ảo nhưng vô dụng khi lọc danh sách trước khi gọi.
  > - **`poutcome` (kết quả chiến dịch):** khả năng cao chỉ xác định được sau khi biết khách có `deposit` hay không, đồng thời **74,6%** bản ghi đang là `unknown`. Em bỏ khỏi biểu đồ chuyển đổi lẫn tập train để tránh overfit và áp dụng công bằng cho cả khách hàng mới."
* **Ghi chú nắm sâu:** Nếu giảng viên hỏi sâu về `poutcome` (*previous outcome*), trả lời lịch sự và chuẩn xác: *"Đúng là chữ `p` là chiến dịch quá khứ, tuy nhiên theo tinh thần thận trọng của thầy và vì 74,6% khách là `unknown`, nhóm chọn phương án an toàn là loại luôn `poutcome` để mô hình dự báo khách quan, dùng được cho tệp khách hàng mới hoàn toàn."*

---

### Slide 11 — Phần 2 • Analyze (Tổng kết): Chân dung & 4 Điểm nghẽn
**Tiêu đề:** `Chân dung khách hàng tiềm năng cao & 4 Điểm nghẽn của chiến dịch cũ`

* **Điểm nhấn thao tác:** Đọc gọn dải màu xanh Navy phía trên, sau đó điểm nhanh 4 số **01 – 04** để chốt lại toàn bộ Phần 2 trước khi sang ML.
* **Lời thoại trình bày:**
  > "Khép lại phần EDA, em đúc kết ngắn gọn **Chân dung khách hàng tiềm năng cao** ở dải màu xanh: đó là nhóm **Hưu trí (65+) hoặc Người trẻ/Sinh viên (18–24)**, **không gánh nợ vay mua nhà hay vay cá nhân**, **số dư dương** (đặc biệt trên 1.708 EUR), **có số di động rõ ràng (`cellular`)** và được **tiếp cận tối đa 3 lần**.
  >
  > Chiến dịch cũ mắc đúng **4 điểm nghẽn**:
  > - **01** Lệch pha độ tuổi khi đổ **50,0%** cuộc gọi vào vùng trũng `35–54`;
  > - **02** Dồn tải sai thời điểm vào **Tháng 5** (2.824 cuộc, chốt 32,8%);
  > - **03** Danh bạ thiếu chuẩn hóa với **21,0%** `contact = unknown`;
  > - **04** Gọi vượt quá 3 lần gây phản cảm và lãng phí hơn **1.200** lượt gọi.
  >
  > Vậy làm sao để tự động chấm điểm từng khách hàng trước khi bấm máy gọi? Em xin mời quý anh chị bước sang Phần 3 — **Model Prediction**."
* **Ghi chú nắm sâu:** Đây là slide "nghỉ nhịp" tuyệt vời giúp ban lãnh đạo không rành ML vẫn nắm trọn 100% insight kinh doanh trước khi nghe phần mô hình.

---

### Slide 12 — Phần 3 • Model Prediction: Feature Engineering, Split 80/20 & `StandardScaler`
**Tiêu đề:** `Feature Engineering, chia 80/20 phân tầng & Pipeline StandardScaler chống Leakage`

* **Điểm nhấn thao tác:** Chỉ thẻ trái (3 biến mới + hộp đỏ các biến bị loại), rồi chỉ thanh chia `80/20` và bảng `ColumnTransformer` bên phải.
* **Lời thoại trình bày:**
  > "Để mô hình học tốt nhất, em thực hiện 3 bước chuẩn bị dữ liệu nghiêm ngặt:
  > - **Thứ nhất, tạo đặc trưng mới (Feature Engineering):**
  >   - **`age_group`** (6 nhóm vòng đời tài chính) giúp mô hình tuyến tính hiểu được quy luật chữ U của độ tuổi;
  >   - **`pdays_group`** xử lý triệt để toàn bộ **74,6% giá trị `NULL`** của `pdays` bằng cách đưa vào nhóm riêng `never_contacted` (kèm 3 mốc `≤ 3 tháng`, `3–6 tháng`, `> 6 tháng`) — nhờ đó **không cần bịa số trung vị giả tạo** mà toàn bộ dữ liệu vẫn còn **0 giá trị `NaN`**;
  >   - **`has_any_loan`** (0/1) gộp `housing` hoặc `loan` để phản ánh thẳng áp lực nợ vay.
  >   - Cùng với biến cờ `was_contacted_before`, sau khi bỏ `duration, poutcome, pdays gốc, deposit`, ta có **17 biến đầu vào sạch**.
  > - **Thứ hai, chia tập dữ liệu `80/20` có phân tầng (`stratify=y`):** Tập **`X_train` gồm 8.929 khách** (bộ đề cương ôn tập) và tập **`X_test` gồm 2.233 khách** (đề thi cuối kỳ niêm phong). Cả hai tập đều giữ nguyên chuẩn xác **47,38% Yes**.
  > - **Thứ ba, đóng gói `ColumnTransformer` vào `Pipeline`:** 5 biến số chuẩn hóa bằng **`StandardScaler`** (đưa về trung bình = 0, độ lệch chuẩn = 1), 2 biến cờ giữ nguyên (`passthrough`), và 10 biến phân loại qua **`OneHotEncoder(drop='first')`**, tạo thành **47 cột đặc trưng số**. Nhờ đóng gói trong `Pipeline`, mọi tham số đều chỉ được `fit` trên tập Train, đảm bảo **0% Data Leakage**."
* **Ghi chú nắm sâu:** Nếu thầy hỏi *"Sao `pdays` không điền bằng trung vị `182`?"*, trả lời ngay: *"Điền 182 cho khách chưa từng gọi sẽ biến họ thành 'đã gọi cách đây 6 tháng' — sai hẳn bản chất nghiệp vụ. Chuyển sang `pdays_group` vừa giữ nguyên ý nghĩa, vừa chạy mượt trên cả 6 thuật toán scikit-learn."*

---

### Slide 13 — Phần 3 • Model Prediction: So sánh 6 Mô hình Baseline (5-Fold CV)
**Tiêu đề:** `XGBoost dẫn đầu 6 mô hình 5-Fold CV (F1 = 0.6857), chênh lệch Train–CV dưới 4%`

* **Điểm nhấn thao tác:** Chỉ dòng đầu bảng (**XGBoost**), rồi chỉ sang **biểu đồ cột đôi bên phải** để cho thấy hai cột `Train F1` và `CV F1` bám rất sát nhau.
* **Lời thoại trình bày:**
  > "Em tiến hành thi tuyển công bằng **6 mô hình phân loại** đại diện từ đơn giản đến nâng cao bằng **`5-Fold Stratified Cross-Validation`** trên tập Train — tức chia tập Train làm 5 phần, xoay vòng học 4 phần và tự kiểm tra 1 phần đủ 5 lượt để lấy điểm trung bình `CV F1-Score`, không phụ thuộc vào may rủi.
  >
  > Một điểm cải tiến quan trọng theo góp ý của thầy là em đã **giới hạn độ sâu (`max_depth`) và kích thước lá tối thiểu** ngay từ bước cơ sở: `Decision Tree = 6`, `Random Forest = 10`, `Gradient Boosting = 3` và `XGBoost = 4`. Nhờ vậy, em đã **triệt tiêu hoàn toàn hiện tượng cây học vẹt `Train F1 = 1,00`**: nhìn biểu đồ bên phải, cả 6 mô hình đều có hai cột `Train F1` và `CV F1` bám sát nhau, **độ chênh lệch (`Gap`) đều dưới 4%** (`0,0058` đến `0,0398`).
  >
  > Kết quả xếp hạng: **`XGBoost` dẫn đầu với `CV F1 = 0,6857`** (`Train F1 = 0,7123`, `Gap = 0,0266`, `Accuracy = 72,79%`, `Precision = 75,80%`), nhỉnh hơn `Gradient Boosting` (`0,6781`), `SVM` (`0,6689`), `Random Forest` (`0,6620`), mốc chuẩn tuyến tính `Logistic Regression` (`0,6574`) và cây đơn `Decision Tree` (`0,6055`). Cơ chế Boosting xây nhiều cây nông nối tiếp tự sửa lỗi giúp XGBoost bắt rất tốt các tương tác phi tuyến của bài toán. Vì vậy em chọn **XGBoost** để đi tiếp vào bước tinh chỉnh siêu tham số."
* **Ghi chú nắm sâu:** Nếu thầy hỏi *"So với lúc chưa giảm `max_depth` thì khác gì?"*, trả lời: *"Trước đó DT và RF để mặc định có `Train F1 = 1,00` (lệch tới 33–38% so với CV), XGB mặc định có `Train F1 = 0,88`. Sau khi giới hạn độ sâu, toàn bộ bảng cân bằng hơn hẳn và `CV F1` của XGB còn nhích nhẹ từ `0,6846` lên `0,6857`."*

---

### Slide 14 — Phần 3 • Model Prediction: Mở rộng `GridSearchCV` (288 tổ hợp) & Độ ổn định
**Tiêu đề:** `Mở rộng GridSearchCV (288 tổ hợp) nâng CV F1 lên 0.6953 & ổn định trên Test`

* **Điểm nhấn thao tác:** Chỉ dòng **Hạng 1** ở bảng Top 5 trên cùng (nhấn mạnh các tham số ở vùng giữa), sau đó chỉ xuống dòng **Tập Test** ở bảng 2 phía dưới và badge xanh **`CHÊNH LỆCH CV – TEST CHỈ 0.0067`**.
* **Lời thoại trình bày:**
  > "Tiếp thu góp ý mở rộng lưới dò của thầy, ở bước `GridSearchCV` em mở rộng `param_grid` lên **288 tổ hợp** với 3 đến 4 mức giá trị mịn cho mỗi tham số — tương đương **1.440 lượt huấn luyện** qua 5 folds.
  >
  > Nhìn vào **bảng Top 5 cấu hình** phía trên, bộ tham số chiến thắng là **`max_depth = 5`**, **`n_estimators = 250`**, **`learning_rate = 0,08`**, **`subsample = 0,8`**, **`min_child_weight = 10`** (kèm `colsample_bytree = 0,8`). Điểm thuyết phục là các tham số chính đều **hội tụ ngay vùng giữa của lưới** (`250` trong `150–300`, `0,08` trong `0,03–0,10`, `0,8` trong `0,7–0,9`), chứng tỏ ta đã bao phủ đúng điểm tối ưu chứ không bị chạm biên. Điểm **`CV F1` tăng từ `0,6857` lên `0,6953`**, với độ chênh `Train - CV` ổn định ở `0,0675`.
  >
  > Cuối cùng, em mới mở niêm phong **Tập Test độc lập gồm 2.233 khách hàng** ở bảng 2: mô hình đạt **`Test F1 = 0,6886`**. Khoảng cách giữa điểm thi thử (`0,6953`) và điểm thi thật (`0,6886`) **chỉ là `0,0067`** — đây là bằng chứng mạnh mẽ nhất khẳng định mô hình tổng quát hóa tốt trên khách hàng mới và không bị Overfitting."
* **Ghi chú nắm sâu:** Tại sao `Gap` trên Train hơi cao hơn một chút ở 6.2 (`0,0675`) so với 6.1 (`0,0266`)? Do `max_depth` tăng nhẹ từ `4` lên `5` và `n_estimators` từ `200` lên `250`, nhưng đổi lại cả `CV F1` lẫn `Test F1` đều tăng và bám sát nhau (`0,6953` vs `0,6886`) — đây là điểm đánh đổi Bias–Variance tối ưu.

---

### Slide 15 — Phần 3 • Model Prediction: Ma trận nhầm lẫn & Hiệu quả Kinh doanh (ROI)
**Tiêu đề:** `Trên tập Test: Tỷ lệ gọi trúng tăng lên 75.31% (+27.9 đ%) & giảm 60.1% cuộc gọi`

* **Điểm nhấn thao tác:** Chỉ vào 2 ô chéo chính trên Heatmap (**`TP = 671`** và **`TN = 955`**), rồi chỉ thẳng vào dòng **Gọi theo mô hình** trong bảng ROI góc dưới bên phải.
* **Lời thoại trình bày:**
  > "Con số **`F1 = 0,6886`** quy đổi ra tiền bạc và vận hành cho ngân hàng như thế nào? Nhìn vào **Ma trận nhầm lẫn (Confusion Matrix)** trên **2.233 khách hàng tập Test**:
  > - **`TP = 671` (30,0%) — Gọi trúng:** Mô hình khuyên gọi và khách hàng đồng ý gửi tiền thật.
  > - **`TN = 955` (42,8%) — Lọc bỏ đúng:** Mô hình khuyên dừng và quả thực khách không có nhu cầu — giúp tiết kiệm lớn chi phí nhân sự.
  > - **`FP = 220` (9,9%) — Gọi nhầm:** Gọi nhưng khách từ chối.
  > - **`FN = 387` (17,3%) — Bỏ sót:** Tại ngưỡng mặc định `0,50`, mô hình hơi ưu tiên độ chắc chắn nên bỏ sót một phần khách.
  >
  > Khi đặt lên **bảng đối chiếu kinh doanh** ở góc dưới phải, hiệu quả cực kỳ ấn tượng: nếu gọi đại trà cả **2.233 người**, tỷ lệ chốt chỉ là **47,38%**. Nếu gọi theo gợi ý mô hình — **chỉ gọi 891 người** — ta chốt được **671 khách**, đẩy **tỷ lệ gọi trúng vọt lên `75,31%` (+27,9 điểm %)** và **cắt giảm `60,1%` khối lượng cuộc gọi** (tiết kiệm **1.342 cuộc** vô ích)."
* **Ghi chú nắm sâu:** Bốn chỉ số đi kèm tại ngưỡng `0,50`: `Accuracy = 72,82%`, `Precision = 75,31%` (`671 / 891`), `Recall = 63,42%` (`671 / 1.058`), `F1 = 0,6886`. Nếu ngân hàng muốn tăng `Recall`, chỉ cần chuyển sang gọi gộp Tầng 1 + Tầng 2 ở Slide 17!

---

### Slide 16 — Phần 3 • Model Prediction: Giải thích Mô hình (`Feature Importance`)
**Tiêu đề:** `Feature Importance: Kênh liên lạc, Mùa vụ & Biến mới has_any_loan dẫn dắt dự báo`

* **Điểm nhấn thao tác:** Chỉ Top 5 cột bên trái (biến gốc), sau đó chỉ vào các **thanh màu cam** ở biểu đồ bên phải (`pdays_group_never_contacted`, `has_any_loan`).
* **Lời thoại trình bày:**
  > "Để mô hình không phải là một 'hộp đen' khó tin, em trích xuất **Feature Importance** để xem `Tuned XGBoost` thực sự dựa vào yếu tố nào để chấm điểm.
  > - Ở biểu đồ bên trái (gom theo biến gốc), dẫn đầu hoàn toàn là **`month` (34,1%)**, **`contact` (16,2%)**, **`pdays_group` (10,1%)**, **`job` (9,9%)**, **`has_any_loan` (6,7%)**, **`previous` (4,0%)** và **`age_group` (4,0%)**.
  > - Nhìn sang biểu đồ chi tiết bên phải, **`contact_unknown` (14,5%)** đứng **Top 1 toàn mô hình** — hoàn toàn khớp với EDA khi thiếu kênh liên lạc làm tỷ lệ chốt rớt một nửa.
  > - Đặc biệt em rất tâm đắc khi **cả 3 biến Feature Engineering tự tạo (tô màu cam) đều lọt Top 7 biến gốc**, và riêng biến **`has_any_loan` đứng Top 3 chi tiết (6,7%)**. Điều này chứng minh **Machine Learning và EDA đồng thuận tuyệt đối** — mô hình đáng tin cậy để đưa vào triển khai thực tế."
* **Ghi chú nắm sâu:** Tại sao `age_group` chiếm 4,0% và `pdays_group` chiếm 10,1% dù không dùng `poutcome`? Vì thông tin lịch sử tương tác (đã từng liên hệ bao lâu rồi) và áp lực nợ vay/nhóm tuổi vốn là quy luật thực tế khách quan.

---

### Slide 17 — Phần 4 • Suggestion: Phân tầng Lead Scoring 3 Nhóm
**Tiêu đề:** `Phân tầng Lead Scoring: Nhóm Ưu tiên cao (25.8% danh sách) chốt thực tế 83.4%`

* **Điểm nhấn thao tác:** Chỉ vào 3 cột tỷ lệ chốt thực tế ở biểu đồ trên phải (**83,4% → 52,9% → 26,1%**), rồi chỉ vào dòng **Tầng 1** và **dải màu cam** dưới bảng.
* **Lời thoại trình bày:**
  > "Bước sang Phần 4 — **Suggestion**, thay vì chỉ trả về nhãn cứng `0` hoặc `1` ở ngưỡng `0,50`, em tận dụng **điểm xác suất (`predict_proba`)** của mô hình để chia khách hàng thành **3 tầng ưu tiên hành động** rất linh hoạt cho phòng Telesales:
  > - **Tầng 1 — Ưu tiên cao (`≥ 0,70`):** Chỉ chiếm **25,8% danh sách** (577 khách) nhưng chốt thành công tới **481 người** — **tỷ lệ chốt thực tế `83,4%`**, nắm giữ **45,5%** tổng số khách hàng muốn gửi tiền!
  > - **Tầng 2 — Tiềm năng vừa (`0,40 – 0,70`):** Chiếm **24,2%** (541 khách), tỷ lệ chốt vẫn đạt **52,9%** (cao hơn mức trung bình gọi đại trà 47,4%), bắt thêm **27,0%** tổng khách gửi.
  > - **Tầng 3 — Tiềm năng thấp (`< 0,40`):** Chiếm gần **một nửa danh sách (`49,9%` — 1.115 khách)** nhưng nếu cố gọi cũng chỉ chốt **26,1%**.
  >
  > **Điểm cực kỳ linh hoạt cho Ban lãnh đạo:** Nếu ngân hàng đang cần **huy động vốn gấp** (muốn ưu tiên `Recall`, tránh bỏ sót khách), chỉ cần hạ ngưỡng xuống **`0,40`** — tức gọi gộp **Tầng 1 + Tầng 2** (`1.118` khách — đúng một nửa danh sách) là đã bắt được **`72,5%` (`767 / 1.058`)** tổng số khách hàng đồng ý gửi tiền mà vẫn cắt bỏ được 50% cuộc gọi lạnh!"
* **Ghi chú nắm sâu:** Slide này giải quyết khéo léo mọi câu hỏi về *Threshold Tuning*: ta không dò ngưỡng làm lộ tập Test mà dùng 2 mốc tròn nghiệp vụ `0,40` và `0,70` để phân bổ ngân sách cực kỳ dễ áp dụng ngoài đời thực.

---

### Slide 18 — Phần 4 • Suggestion: Kế hoạch Hành động 3 Tầng & 4 Chiến lược Trọng tâm
**Tiêu đề:** `Kế hoạch hành động 3 tầng cho Telesales & 4 Chiến lược tối ưu chiến dịch tiếp theo`

* **Điểm nhấn thao tác:** Quét nhanh 3 dòng của **Bảng quy đổi trên mỗi 10.000 KH**, rồi chốt 4 thẻ chiến lược ở nửa dưới.
* **Lời thoại trình bày:**
  > "Để Ban lãnh đạo dễ hình dung quy mô triển khai, em quy đổi bảng phân tầng trên mỗi **10.000 khách hàng**:
  > - **Tầng 1 (`~2.580 KH` — chốt 83,4%):** Giao tư vấn viên kinh nghiệm **gọi Telesales 1-1 ngay trong tuần đầu**, ưu tiên giới thiệu gói kỳ hạn linh hoạt hoặc ưu đãi lãi suất cho khách `65+`, `18–24` và khách sạch nợ.
  > - **Tầng 2 (`~2.420 KH` — chốt 52,9%):** **Gọi có chọn lọc (tối đa 3 lần)** sau khi hoàn tất Tầng 1, cá nhân hóa thông điệp theo nghề nghiệp và số dư.
  > - **Tầng 3 (`~4.990 KH` — chốt 26,1%):** **Dừng gọi điện lạnh** để tiết kiệm gần 50% chi phí nhân sự và tránh làm phiền; chuyển sang kênh **Email / App / SMS tự động** chi phí thấp.
  >
  > Song song với mô hình, ngân hàng nên triển khai **4 chiến lược vận hành bền vững**:
  > 1. **Chuẩn hóa danh bạ `Cellular`** trên CRM để giảm mạnh `contact = unknown` (yếu tố kéo tụt dự báo lớn nhất: 14,5%).
  > 2. **Tái phân bổ lịch gọi theo Quý:** giảm dồn tải vào Tháng 5, phân bổ đều sang các đợt cuối quý (`Mar, Sep, Oct, Dec`) đi kèm lọc tệp sạch.
  > 3. **Áp trần tự động tối đa 3 cuộc gọi/khách hàng** để giữ hiệu suất ~46,8% và bảo vệ hình ảnh thương hiệu.
  > 4. **Nâng cấp dữ liệu & A/B Testing:** bổ sung lịch sử giao dịch 3 tháng gần nhất, tương tác App, lãi suất thị trường và thử nghiệm A/B ngưỡng gọi theo chi phí thực tế."
* **Ghi chú nắm sâu:** Nếu Stakeholder hỏi *"Triển khai mất bao lâu?"*, gợi ý ngắn gọn: *Tuần 1 làm sạch số điện thoại & chấm điểm danh sách bằng XGBoost; Tuần 2–3 gọi Tầng 1 & theo dõi tỷ lệ chốt; Tuần 4 đánh giá và mở rộng Tầng 2.*

---

### Slide 19 — Trang cảm ơn & Mời đặt câu hỏi
**Tiêu đề:** `Cảm ơn đã lắng nghe!`

* **Điểm nhấn thao tác:** Dừng lại 1 giây, cúi đầu nhẹ và mỉm cười mở rộng tay mời câu hỏi.
* **Lời thoại trình bày:**
  > "Trên đây là toàn bộ phần trình bày dự án **Phân tích và Tối ưu hóa Chiến dịch Tiếp thị Tiền gửi Có kỳ hạn** của em. Tóm lại một câu ngắn gọn: dự án đã giúp xác định đúng chân dung khách hàng, giải mã các điểm nghẽn vận hành và xây dựng mô hình `XGBoost` ổn định giúp **tăng tỷ lệ gọi trúng từ 47,4% lên 75,3%** (và lên tới **83,4%** ở nhóm Tầng 1). Em xin chân thành cảm ơn Ban giám khảo và quý anh chị đã lắng nghe, và rất mong nhận được các câu hỏi, góp ý ạ!"

---

## PHẦN C. CẨM NANG 10 CÂU HỎI PHẢN BIỆN THƯỜNG GẶP (Q&A CHEAT SHEET)

| STT | Câu hỏi Ban giám khảo / Stakeholders có thể hỏi | Câu trả lời mẫu ngắn gọn, chắc chắn |
| :---: | :--- | :--- |
| **1** | *Tại sao phát hiện nhiều Outliers (`balance` 9,5%, `campaign` 5,4%) mà em không xóa?* | Vì IQR là công cụ **phát hiện**, không phải lệnh xóa. Các giá trị đó đều có thật (khách hưu trí 75–95 tuổi, khách giàu 81.204 EUR, người âm tài khoản, gọi lặp nhiều lần). Xóa đi sẽ làm mất chính nhóm khách hàng đặc thù và quan trọng nhất của ngân hàng. |
| **2** | *Tại sao em đổi `pdays = -1` sang `NULL`, rồi sau đó lại biến thành `pdays_group` mà không điền số trung vị?* | `-1` là mã quy ước "chưa từng liên hệ" (74,6%), không phải số ngày âm. Khi đổi sang `NULL`, trung bình về đúng thực tế (`51 → 205 ngày`), outlier IQR giảm từ `2.750` xuống `32` và tương quan lật về đúng chiều âm (`-0,144`). Khi train mô hình, nếu điền trung vị `182` sẽ biến khách mới thành "đã gọi 6 tháng trước" — sai nghiệp vụ; gom vào `pdays_group` (có nhóm `never_contacted`) vừa sạch `NaN` vừa giữ trọn ý nghĩa. |
| **3** | *Em có import `SMOTE` ở đầu notebook, sao lúc train lại không dùng?* | Dạ nhóm chuẩn bị sẵn thư viện, nhưng sau EDA thấy biến mục tiêu `deposit` đã gần cân bằng (`47,38% Yes / 52,62% No`, tỷ lệ `~1 : 1,11`). Dùng `SMOTE` ở tỷ lệ này không cải thiện hiệu năng mà còn dễ sinh dữ liệu nội suy giả trên các cột One-Hot, nên nhóm chủ động không dùng dựa trên bằng chứng dữ liệu. |
| **4** | *Sao em loại bỏ cả `duration` lẫn `poutcome` khỏi mô hình?* | `duration` chắc chắn gây **Data Leakage** vì chỉ biết thời lượng sau khi cúp máy. Còn `poutcome`, khả năng cao chỉ xác định được sau khi biết kết quả chiến dịch và có tới `74,6%` là `unknown` — loại cả hai giúp mô hình trung thực, không bị overfit và áp dụng công bằng cho cả khách hàng mới trước khi gọi. |
| **5** | *Tương quan tuyến tính của tuổi với `deposit` gần bằng 0, sao em vẫn khẳng định tuổi rất quan trọng?* | Vì hệ số tương quan Pearson chỉ đo **quan hệ đường thẳng**, còn tuổi tác động theo **hình chữ U** (trẻ `18–24`: `73,4%`, giữa `35–54`: `~41,8%`, lớn `65+`: `80,2%`). Hai đầu cao triệt tiêu khúc giữa thấp; nên em tạo biến `age_group` (6 nhóm vòng đời) để mô hình nắm bắt được quy luật này. |
| **6** | *Tháng 12 chốt tới 90,9%, vậy năm sau có nên dồn 100% cuộc gọi vào Tháng 12 không?* | **Không ạ.** Tháng 12 chỉ có `110` cuộc gọi và dữ liệu chứng minh đó là các đợt gọi chọn lọc (nợ nhà chỉ `18–22%`, khách cũ `36–60%`), khác hẳn Tháng 5 gọi đại trà (`84%` nợ nhà, `50,1%` thiếu kênh). Đây là **tương quan kèm chọn lọc mẫu**, nên em đề xuất phân bổ đều hơn sang các quý và **A/B test mở rộng dần**. |
| **7** | *Em dùng `StandardScaler` ở đâu và làm sao đảm bảo không rò rỉ dữ liệu?* | Em dùng `StandardScaler` (đưa 5 biến số về `TB = 0`, `ĐLC = 1`) bên trong **`ColumnTransformer` gắn vào `Pipeline`** của từng mô hình. Do đó khi chạy `5-Fold CV` hay dự đoán `X_test`, bộ chuẩn hóa chỉ `fit` trên tập Train và `transform` sang Validation/Test — tuyệt đối không rò rỉ dữ liệu. |
| **8** | *Bằng chứng nào cho thấy mô hình cuối cùng của em không bị Overfitting?* | Có **2 lớp bằng chứng**: (1) Ở Mục `6.1`, sau khi giới hạn `max_depth`, toàn bộ 6 mô hình đều hết `Train F1 = 1,00` và có `Gap (Train - CV) < 4%`. (2) Ở Mục `6.2` & `7.1`, `Tuned XGBoost` đạt `CV F1 = 0,6953` và chấm trên tập Test độc lập (`2.233` KH) đạt `Test F1 = 0,6886` — **chênh lệch chỉ `0,0067`**. |
| **9** | *Tại sao chọn `F1-Score` thay vì chỉ dùng `Accuracy`, và nếu ngân hàng muốn tăng `Recall` thì làm sao?* | `Accuracy` không tách được lỗi gọi nhầm (`FP`) và bỏ sót (`FN`), trong khi `F1-Score` cân bằng cả `Precision` lẫn `Recall`. Nếu ngân hàng cần huy động vốn gấp để tăng `Recall`, chỉ cần hạ ngưỡng từ `0,50` xuống `0,40` — tương đương gọi gộp **Tầng 1 + Tầng 2 (`50,1%` tệp)** ở Slide 17, giúp nâng `Recall` từ **`63,4%` lên `72,5%`**. |
| **10** | *Nếu ngày mai đưa mô hình vào chạy thật cho phòng Marketing, quy trình sẽ diễn ra như thế nào?* | Đầu tháng xuất danh sách khách hàng (17 thuộc tính đầu vào đã làm sạch số di động `cellular`), đẩy qua `Pipeline` của `Tuned XGBoost` đã lưu để chấm xác suất gửi tiền → chia tự động 3 file: **Tầng 1 (`≥ 70%`)** giao Telesales gọi ngay (tối đa 3 lần), **Tầng 2 (`40–70%`)** gọi đợt hai khi còn nguồn lực, **Tầng 3 (`< 40%`)** chạy Email/App tự động. Cuối tháng thu kết quả thực tế để hiệu chỉnh lại mô hình. |
