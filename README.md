# 📊 Phân tích & Tối ưu hóa Chiến dịch Tiếp thị Tiền gửi Có kỳ hạn (Bank Marketing ML Analysis)

> **Đồ án Data Analyst & Machine Learning** — Phân tích hành vi khách hàng, tối ưu hóa chiến dịch *Outbound Telemarketing* và xây dựng mô hình dự báo khả năng đăng ký tiền gửi có kỳ hạn (*Term Deposit*) nhằm nâng cao tỷ lệ chuyển đổi và cắt giảm chi phí vận hành.

- **Tác giả:** Nguyễn Minh Khoa (*X-Data Level 3 – Data Analyst*)
- **Ngôn ngữ & Công cụ:** Python, Jupyter Notebook, Pandas, Scikit-Learn, XGBoost, Matplotlib, Seaborn, Plotly
- **Dữ liệu:** `bank.csv` — 11.162 khách hàng × 17 thuộc tính

---

## 1. Tóm tắt Bài toán Kinh doanh & Mục tiêu Phân tích

### Bối cảnh & Vấn đề (Problem Statement)
Trong ngân hàng bán lẻ (*Retail Banking*), **tiền gửi có kỳ hạn (Term Deposit)** là nguồn huy động vốn cốt lõi và thường được tiếp thị qua kênh gọi điện trực tiếp (*Outbound Telemarketing*). Tuy nhiên, phương thức **gọi điện đại trà** gây ra hai hệ quả lớn:
- Lãng phí chi phí nhân sự, thời gian và nguồn lực Telesales vào tệp khách hàng ít có nhu cầu.
- Gây phiền hà cho khách hàng khi bị tiếp cận lặp lại quá nhiều lần.

### Mục tiêu Phân tích (Business & Analytics Goals)
1. **Phân tích hành vi khách hàng (EDA):** Trả lời 4 câu hỏi cốt lõi — *gọi ai, vào thời điểm nào, qua kênh nào, và tần suất bao nhiêu lần là tối ưu*.
2. **Xây dựng mô hình Machine Learning:** Dự đoán xác suất khách hàng đồng ý gửi tiền có kỳ hạn (`deposit = yes/no`) trước khi bấm máy gọi (không dùng biến gây rò rỉ dữ liệu).
3. **Chuyển hóa thành hành động:** Ứng dụng điểm xác suất (*Lead Scoring*) để phân tầng danh sách ưu tiên gọi cho đội ngũ Telesales, giúp tăng tỷ lệ chốt đơn và tối ưu hóa chi phí vận hành.

---

## 2. Cấu trúc Thư mục Repo

```text
Bank-Marketing-ML-Analysis/
├── Final_Project_ML.ipynb                 # Notebook chính: Làm sạch, EDA, Feature Engineering, 5-Fold CV, GridSearchCV & Lead Scoring
├── bank.csv                               # Bộ dữ liệu gốc (11.162 dòng × 17 cột)
├── FN_Project_ML.pptx                     # Slide thuyết trình báo cáo (20 slides, gồm cả Data Dictionary)
├── Bank_Marketing_Presentation_Script.md  # Kịch bản thuyết trình chi tiết & bộ 10 câu hỏi phản biện (Q&A Cheat Sheet)
├── Bank_Marketing_Presentation_Script.docx# Bản Word của kịch bản thuyết trình
├── FN_Project_ML.docx                     # Tài liệu báo cáo tổng hợp dạng Word
├── .gitignore                             # Cấu hình loại trừ file tạm, cache & môi trường ảo
└── README.md                              # Tài liệu giới thiệu dự án
```

---

## 3. Công nghệ, Quy trình & Mô hình Machine Learning

### Tech Stack
- **Xử lý dữ liệu:** `numpy`, `pandas`
- **Trực quan hóa:** `matplotlib`, `seaborn`, `plotly`
- **Tiền xử lý & Validation:** `scikit-learn` (`ColumnTransformer`, `Pipeline`, `StandardScaler`, `OneHotEncoder`, `StratifiedKFold`, `cross_validate`, `GridSearchCV`)
- **Mô hình hóa:** `scikit-learn`, `xgboost`
- **Thư viện bổ trợ (đã import để sẵn sàng xử lý mất cân bằng khi cần):** `imbalanced-learn` (`SMOTE`, `RandomOverSampler`, `RandomUnderSampler`, `NearMiss`)

### Xử lý Dữ liệu & Feature Engineering (Chống Data Leakage)
- **Kiểm tra dữ liệu:** `11.162` bản ghi, `17` thuộc tính (`7` biến số, `9` biến phân loại, `1` biến mục tiêu `deposit`), `0` dòng trùng lặp, `0` giá trị `NaN` ban đầu. Giữ nguyên `"unknown"` thành một nhóm riêng vì mang tín hiệu dự báo mạnh (`contact = unknown`: `2.346` dòng).
- **Xử lý mã đặc biệt `pdays = -1 → NULL`:** Tạo trước biến cờ `was_contacted_before` (`1/0`) rồi mới chuyển `8.324` giá trị `-1` (`74,57%` — khách chưa từng được liên hệ) thành `NaN`. Nhờ đó trung bình `pdays` phản ánh đúng thực tế (`204,82` ngày) và số ngoại lệ theo IQR giảm từ `2.750` xuống chỉ còn `32` (`1,13%`).
- **Tạo 3 đặc trưng mới:**
  - `age_group`: Chia 6 nhóm theo vòng đời tài chính (`18-24`, `25-34`, `35-44`, `45-54`, `55-64`, `65+`) để mô hình tuyến tính nắm bắt quy luật hình chữ U.
  - `pdays_group`: Gom `pdays` thành 4 nhóm (`never_contacted`, `<= 3_months`, `3_6_months`, `> 6_months`), xử lý sạch `NaN` mà không cần điền trung vị giả tạo.
  - `has_any_loan`: Biến cờ `1/0` tổng hợp áp lực nợ vay (`housing == "yes"` hoặc `loan == "yes"`).
- **Loại bỏ biến gây rò rỉ / không phù hợp dự báo trước cuộc gọi:** Loại bỏ `duration` (chỉ biết sau khi kết thúc cuộc gọi — *Data Leakage*), `poutcome` (tránh phụ thuộc kết quả chiến dịch và có `74,6%` giá trị `unknown`), và `pdays` gốc (đã được thay thế bởi `was_contacted_before` và `pdays_group`).
- **Chia tập & Pipeline:** Chia **80% Train (`8.929` dòng) / 20% Test (`2.233` dòng)** có phân tầng (`stratify=y`, tỷ lệ `yes = 47,38%` ở cả 2 tập). Không áp dụng `SMOTE` vì biến mục tiêu gần cân bằng (`47,38% Yes / 52,62% No`). Toàn bộ `StandardScaler` (`5` biến số), `passthrough` (`2` biến cờ) và `OneHotEncoder(drop="first")` (`10` biến phân loại → tổng `47` cột) được đóng gói trong `Pipeline` để đảm bảo **0% Data Leakage**.

### 6 Mô hình Machine Learning được so sánh
1. `XGBoost` (`XGBClassifier`) — *được chọn tinh chỉnh sâu với `GridSearchCV`*
2. `Gradient Boosting` (`GradientBoostingClassifier`)
3. `SVM (SVC)` (nhân RBF)
4. `Random Forest` (`RandomForestClassifier`)
5. `Logistic Regression`
6. `Decision Tree` (`DecisionTreeClassifier`)

> **Kiểm soát Overfitting:** Giới hạn độ sâu (`max_depth`) và kích thước lá tối thiểu ngay từ vòng Baseline giúp toàn bộ 6 mô hình có độ chênh lệch `Train F1 - CV F1` dưới **4%** (`0,0058 – 0,0398`).

---

## 4. Key Insights & Kết quả Đánh giá Mô hình Thực tế

### A. Key Insights từ EDA (`bank.csv` — 11.162 khách hàng)
- **Biến mục tiêu gần cân bằng:** `5.289` khách đồng ý gửi (`47,38%`) vs `5.873` khách từ chối (`52,62%`) → chọn **`F1-Score`** làm thước đo chính.
- **Quy luật chữ U theo độ tuổi (Vòng đời tài chính):**
  - Nhóm **65+** chốt cao nhất (**`80,2%`**, `n = 425`) và nhóm **18–24** đạt **`73,4%`** (`n = 282`), nhưng tổng cộng hai nhóm này chỉ chiếm **`6,3%`** danh sách gọi.
  - Ngược lại, **`50,0%`** tổng cuộc gọi đang rơi vào vùng trũng **`35–44` (`41,7%`)** và **`45–54` (`41,9%`)**.
- **Áp lực nợ vay & Số dư tài khoản:**
  - Khách **không vay mua nhà** chốt **`57,03%`** (`housing = no`) so với **`36,64%`** ở nhóm đang vay (`+20,39` điểm %).
  - Khách **không vay cá nhân** chốt **`49,53%`** (`loan = no`) so với **`33,15%`** ở nhóm đang vay.
  - Trung vị số dư (`balance`) của nhóm đồng ý gửi là **`733 EUR`**, cao hơn **`+77%`** so với nhóm từ chối (`414 EUR`).
- **Nghịch lý mùa vụ Tháng 5:**
  - **Tháng 5 (`may`)** có lượng cuộc gọi lớn nhất (**`2.824` cuộc**) nhưng tỷ lệ chốt chạm đáy (**`32,8%`**) do chất lượng tệp kém (`84,0%` đang vay mua nhà, `50,1%` `contact = unknown`, chỉ `4,8%` `poutcome = success`).
  - Các tháng **`mar`, `sep`, `oct`, `dec`** có lượng gọi ít (`110 – 392` cuộc) nhưng chốt **`82,4% – 90,9%`** nhờ tệp gọi chọn lọc (`18,2% – 22,5%` nợ nhà, `0,9% – 5,4%` thiếu kênh, `36,2% – 59,6%` khách cũ).
- **Kênh liên lạc & Điểm gãy cuộc gọi thứ 3:**
  - Kênh **`cellular`** đạt **`54,33%`**, cao hơn gấp đôi nhóm **`unknown` (`22,59%`)** (và `telephone` đạt `50,39%`).
  - Hiệu suất theo số lần gọi (`campaign`): `1` lần (**`53,4%`**), `2` lần (**`46,3%`**), `3` lần (**`46,8%`**) — **nhưng từ lần 4 (`41,1%`), lần 5 (`36,8%`) đến `> 5` lần (`29,2%`) tỷ lệ chốt tụt dốc rõ rệt**.

### B. Kết quả So sánh 6 Mô hình Baseline (`5-Fold Stratified CV` trên tập Train)

*(Trích xuất trực tiếp từ output Mục 6.1 của `Final_Project_ML.ipynb`)*

| Hạng | Mô hình | CV F1-Score (Chính) | Train F1-Score | Chênh lệch (Train - CV) | CV Accuracy | CV Precision | CV Recall | Thời gian (s) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **XGBoost** | **0.6857** | 0.7123 | 0.0266 | **0.7283** | 0.7586 | **0.6261** | 0.97 |
| 2 | Gradient Boosting | 0.6781 | 0.7003 | 0.0223 | 0.7212 | 0.7488 | 0.6199 | 5.24 |
| 3 | SVM (SVC) | 0.6689 | 0.7087 | 0.0398 | 0.7225 | **0.7690** | 0.5928 | 23.34 |
| 4 | Random Forest | 0.6620 | 0.6999 | 0.0380 | 0.7113 | 0.7439 | 0.5970 | 2.29 |
| 5 | Logistic Regression | 0.6574 | 0.6632 | **0.0058** | 0.6982 | 0.7111 | 0.6117 | 0.56 |
| 6 | Decision Tree | 0.6055 | 0.6344 | 0.0289 | 0.6785 | 0.7283 | 0.5245 | 0.39 |

### C. Tinh chỉnh Siêu tham số (`GridSearchCV` — 288 tổ hợp × 5 folds = 1.440 lượt)
- **Bộ tham số tối ưu của `Tuned XGBoost`:** `max_depth = 5`, `n_estimators = 250`, `learning_rate = 0.08`, `subsample = 0.8`, `min_child_weight = 10` (cùng `colsample_bytree = 0.8`).
- **Kết quả sau tinh chỉnh:** `CV F1-Score` tăng từ **`0.6857` → `0.6953`** (`Train F1 = 0.7628`, chênh lệch `Train - CV = 0.0675`).

### D. Đánh giá Cuối cùng trên Tập Test Độc lập (`2.233` khách hàng)

*(Trích xuất trực tiếp từ output Mục 7.1 của `Final_Project_ML.ipynb`)*

| Chỉ số | Giá trị trên Tập Test | Ý nghĩa nghiệp vụ |
| :--- | :---: | :--- |
| **F1-Score (Metric chính)** | **0.6886** | Cân bằng giữa Precision & Recall; khớp sát `CV F1 = 0.6953` (chênh chỉ **`0.0067`**) |
| **Accuracy** | **0.7282 (72.82%)** | Độ chính xác dự đoán tổng thể |
| **Precision (Lớp Có gửi = 1)** | **0.7531 (75.31%)** | Trong số khách mô hình khuyên gọi, `75.31%` đồng ý gửi thật (`+27.9` điểm % so với gọi đại trà `47.38%`) |
| **Recall (Lớp Có gửi = 1)** | **0.6342 (63.42%)** | Bắt được `671 / 1.058` khách hàng thực sự muốn gửi tiền tại ngưỡng `0.50` |

**Chi tiết Classification Report (Tập Test — `2.233` khách hàng):**

| Lớp | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| Không gửi (`0`) | 0.71 | 0.81 | 0.76 | 1.175 |
| Có gửi (`1`) | **0.75** | **0.63** | **0.69** | 1.058 |
| *Weighted Avg* | 0.73 | 0.73 | 0.73 | 2.233 |

**Ma trận nhầm lẫn (Confusion Matrix) & Hiệu quả Kinh doanh (ROI):**
- **`TP = 671`** (gọi trúng khách đồng ý gửi) | **`TN = 955`** (lọc bỏ chính xác khách không có nhu cầu)
- **`FP = 220`** (gọi nhầm người từ chối) | **`FN = 387`** (bỏ sót khách muốn gửi ở ngưỡng `0.50`)
- Thay vì gọi đại trà **`2.233`** khách (tỷ lệ chốt **`47.38%`**), khi gọi theo mô hình chỉ cần gọi **`891`** khách để chốt **`671`** người → **tỷ lệ gọi trúng tăng lên `75.31%` (`+27.9` điểm %)** và **cắt giảm `60.1%` khối lượng cuộc gọi (`1.342` cuộc)**.

### E. Phân tầng Danh sách Ưu tiên Gọi (*Lead Scoring* trên Tập Test)

*(Trích xuất trực tiếp từ output Mục 7.3 của `Final_Project_ML.ipynb`)*

| Phân tầng hành động Telesales | Xác suất dự báo | Số khách (n) | Tỷ trọng danh sách (%) | Số khách gửi thật | Tỷ lệ chốt thực tế (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Nhóm 1 — Ưu tiên cao** | `>= 70%` | 577 | 25.8% | 481 | **83.4%** |
| **Nhóm 2 — Tiềm năng vừa** | `40% – 70%` | 541 | 24.2% | 286 | **52.9%** |
| **Nhóm 3 — Tiềm năng thấp** | `< 40%` | 1.115 | 49.9% | 291 | **26.1%** |

> **Linh hoạt vận hành:** Khi ngân hàng cần đẩy mạnh huy động vốn (ưu tiên `Recall`), chỉ cần hạ ngưỡng sang gọi gộp **Nhóm 1 + Nhóm 2** (`1.118` khách — `50,1%` danh sách) là đã tiếp cận được **`767 / 1.058` (`72,5%`)** khách hàng thực sự muốn gửi tiền trong khi vẫn cắt giảm được gần một nửa cuộc gọi lạnh.

---

## 5. Đề xuất Hành động Kinh doanh

1. **Chuyển từ "Gọi đại trà" sang "Gọi theo Lead Scoring 3 tầng":**
   - **Nhóm 1 (`>= 70%`, ~25,8% danh sách):** Giao tư vấn viên giàu kinh nghiệm gọi Telesales 1-1 ngay trong tuần đầu (tỷ lệ chốt thực tế **`83,4%`**).
   - **Nhóm 2 (`40% – 70%`, ~24,2% danh sách):** Gọi có chọn lọc khi còn nguồn lực (tỷ lệ chốt **`52,9%`**), cá nhân hóa thông điệp theo nghề nghiệp & số dư.
   - **Nhóm 3 (`< 40%`, ~49,9% danh sách):** Dừng gọi điện lạnh để tiết kiệm chi phí nhân sự và tránh làm phiền; chuyển sang kênh tự động chi phí thấp (Email / App Notification / SMS).
2. **Tập trung đúng phân khúc Vòng đời tài chính & Sức khỏe dòng tiền:**
   - Ưu tiên khai thác nhóm **Hưu trí (`65+`: `80,2%`)**, **Sinh viên / Mới ra trường (`18–24`: `73,4%`)**, **Tiền hưu trí (`55–64`: `51,0%`)**, cùng tệp khách **không gánh nợ vay (`has_any_loan = 0`)** có số dư dương.
3. **Chuẩn hóa dữ liệu kênh liên lạc & Tái phân bổ lịch gọi theo Quý:**
   - Làm sạch số điện thoại di động (**`cellular`**) trên CRM trước chiến dịch để giảm nhóm **`contact = unknown`** (`22,6%` chốt đơn).
   - Giảm dồn tải vào Tháng 5 đại trà (`32,8%`); phân bổ ngân sách đều hơn sang các đợt cuối quý (`mar`, `sep`, `oct`, `dec`) đi kèm lọc chất lượng danh sách và **A/B Testing**.
4. **Áp trần tần suất gọi tối đa 3 lần (*Frequency Capping*):**
   - Giới hạn **tối đa 3 cuộc gọi / khách hàng / chiến dịch** (duy trì hiệu suất ~`46,8%`), chấm dứt việc gọi lặp 5–60 lần gây phản cảm và làm tỷ lệ chốt rớt dưới `30%`.

---

## 6. Hướng dẫn Clone và Chạy lại Dự án

### Bước 1: Clone repository
```bash
git clone https://github.com/MinhKhoa4124/Bank-Marketing-ML-Analysis.git
cd Bank-Marketing-ML-Analysis
```

### Bước 2: Tạo môi trường ảo & Cài đặt thư viện
```bash
python -m venv venv

# Trên Linux / macOS:
source venv/bin/activate
# Trên Windows (PowerShell):
# .\venv\Scripts\Activate.ps1

pip install numpy pandas matplotlib seaborn plotly scikit-learn xgboost imbalanced-learn jupyter
```

### Bước 3: Mở và chạy Notebook
```bash
jupyter notebook Final_Project_ML.ipynb
```
- Chọn **Kernel → Restart & Run All** để tái lập toàn bộ bảng thống kê, biểu đồ EDA, kết quả `5-Fold CV`, `GridSearchCV` (`288` tổ hợp) và bảng `Lead Scoring`.
- Đảm bảo file dữ liệu `bank.csv` nằm cùng thư mục với `Final_Project_ML.ipynb`.

---

*Nếu bạn quan tâm đến bài thuyết trình và bộ câu hỏi phản biện chi tiết, vui lòng xem thêm [`FN_Project_ML.pptx`](./FN_Project_ML.pptx) và [`Bank_Marketing_Presentation_Script.md`](./Bank_Marketing_Presentation_Script.md).*
