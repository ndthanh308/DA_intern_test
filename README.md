# 🎮 Game Data Analytics - Drop-off & Difficulty Analysis

## 📋 Giới Thiệu Repo

Repo này là một bài phân tích dữ liệu **chuyên sâu về hành vi người chơi game** nhằm xác định các level có vấn đề về **độ khó** (Difficulty) và **tỷ lệ rời bỏ** (Drop-off Rate).

Bằng cách kết hợp **Exploratory Data Analysis (EDA)**, **thống kê toán học**, và **Machine Learning**, chúng tôi xác định chính xác:
- 🔴 Những level **quá khó/dễ** gây sốc (Anomalies)
- 📉 Những level có **tỷ lệ bỏ cuộc cao** nhất
- 🧠 Mô thức hành vi tâm lý của người chơi khi quyết định rời bỏ
- 💡 Các khuyến nghị tối ưu hóa thiết kế game

---

## 🎯 Mục Tiêu Chính

### Phân tích 2 targets chính:

| Target | Mô Tả | Phương Pháp |
|--------|-------|-----------|
| **Drop-off Analysis** | Tại sao người chơi bỏ cuộc? Ở level nào? | Cách 1: Rời bỏ tuyệt đối / Cách 2: Nản chí sau trận thua |
| **Difficulty Analysis** | Level nào quá khó/dễ bất thường? | Mô hình Heuristic + Phát hiện đột biến cục bộ (Local Window Anomaly Detection) |

---

## 📁 Cấu Trúc Repo

```
DA_intern_test/
├── 📓 eda.ipynb                    # Notebook phân tích chính (⭐ File chạy được)
├── 📄 README.md                     # Hướng dẫn này
├── 📋 requirements.txt              # Danh sách dependencies
├── 📋 Test_information.md           # Yêu cầu chi tiết bài toán
├── 📝 abstract_plan.md              # Kế hoạch & chiến lược phân tích
├── 📁 data/
│   ├── raw.csv                      # Dữ liệu gốc (116K+ event logs)
│   └── cleaned.csv                  # Dữ liệu đã làm sạch (sau xử lý)
├── 🐍 venv/                         # Virtual Environment (Python 3.x)
└── .gitignore                       # Git ignore file
```

### 📋 Giải Thích Chi Tiết Các File/Folder

#### **🔧 File Thực Thi**

| File | Tác Dụng |
|------|---------|
| **eda.ipynb** | Jupyter Notebook chứa toàn bộ workflow phân tích từ A-Z, bao gồm: Section a (Business Understanding), b (Data Inspection), c (Data Cleaning), d (Target Engineering), e (EDA), f (Data Storytelling), g (Statistical Validation), etc. |

#### **📊 Data Files**

| File | Kích Thước | Tác Dụng |
|------|-----------|---------|
| **data/raw.csv** | ~116K rows × 14 columns | Dữ liệu gốc từ Google Sheets - Log sự kiện người chơi game gốc (chưa xử lý) |
| **data/cleaned.csv** | ~115K rows × 14 columns | Dữ liệu đã làm sạch sau khi xử lý missing values, duplicates, chuẩn hóa types |

#### **📚 Tài Liệu**

| File | Nội Dung |
|------|---------|
| **Test_information.md** | Mô tả chi tiết bài toán, các trường dữ liệu (14 cột), yêu cầu phân tích |
| **abstract_plan.md** | Kế hoạch phân tích toàn bộ workflow, section-by-section breakdown |
| **requirements.txt** | Danh sách thư viện cần cài đặt |

---

## 🚀 Hướng Dẫn Setup & Chạy Notebook

### **Bước 1: Clone Repository & Chuẩn Bị Môi Trường**

```bash
# Di chuyển đến thư mục dự án
cd DA_intern_test

# Tạo Virtual Environment (Python 3.8+)
python -m venv venv

# Kích hoạt Virtual Environment
# Trên Windows:
venv\Scripts\activate

# Trên macOS/Linux:
source venv/bin/activate
```

### **Bước 2: Cài Đặt Dependencies**

```bash
# Cập nhật pip
pip install --upgrade pip

# Cài đặt tất cả thư viện từ requirements.txt
pip install -r requirements.txt
```

### **Bước 3: Kiểm Tra Cài Đặt**

```bash
# Kiểm tra các package đã cài đặt
pip list

# Kiểm tra Jupyter notebook
jupyter --version
```

### **Bước 4: Chạy Jupyter Notebook**

```bash
# Khởi động Jupyter Notebook server
jupyter notebook

# Hoặc sử dụng Jupyter Lab (giao diện hiện đại hơn)
jupyter lab
```

Sau khi chạy lệnh trên, browser sẽ mở tự động ở `http://localhost:8888`. Mở file `eda.ipynb` và bắt đầu chạy các cell từ trên xuống.

### **Bước 5: Thực Thi Notebook**

- **Chạy từng cell riêng lẻ:** Chọn cell → Bấm `Shift + Enter`
- **Chạy toàn bộ notebook:** Menu → `Cell` → `Run All`
- **Chạy lại từ đầu:** Menu → `Kernel` → `Restart & Clear Output`

---

## 📊 Dòng Chảy Phân Tích (Workflow)

Notebook được thiết kế theo cấu trúc tuần tự:

```
Section a: Tổng Quan Bài Toán
    ↓
Section b: Khám Phá & Hiểu Dữ Liệu Thô
    ↓
Section c: Làm Sạch Dữ Liệu
    ↓
Section d: Thiết Kế Biến Mục Tiêu (Drop-off v1/v2, Difficulty v1/v2)
    ↓
Section e: Phân Tích Khám Phá Chuyên Sâu (EDA)
    ↓
Section f: Kể Chuyện Bằng Trực Quan Hóa (Storytelling & Dashboard)
```

---

## ✅ Hoàn Thành (Completed)

### **Section a - Business Understanding** ✔️
- [x] Giới thiệu bối cảnh bài toán
- [x] Định nghĩa mục tiêu phân tích chính
- [x] Trình bày 2 target: Drop-off Analysis & Difficulty Analysis
- [x] Xác định đây là bài toán Classification

### **Section b - Data Inspection & Profiling** ✔️
- [x] Kiểm tra dataset shape, structure, memory usage
- [x] Phân tích Column names & Data Types
- [x] Thống kê Missing Values & phát hiện missing có cấu trúc
- [x] Kiểm tra Exact Duplicates (616 rows)
- [x] Phân tích Unique Values & Cardinality
- [x] Đánh giá Data Quality Issues & anomalies

### **Section c - Data Cleaning** ✔️
- [x] Loại bỏ exact duplicate rows (616 rows)
- [x] Xử lý missing values thông minh theo ngữ cảnh:
  - [x] Forward Fill/Backward Fill `user_id` & `level` qua `session_id`
  - [x] Giữ nguyên missing của `time_played` và `is_success` (structured missing)
  - [x] Fill `game_mode` bằng mode theo từng user
  - [x] Gán Dummy IDs cho ghost sessions
- [x] Chuẩn hóa data types: `level` → int, `is_success` → float
- [x] Strip khoảng trắng & chuẩn hóa blank strings
- [x] Giám sát outliers (time_played)
- [x] Lưu cleaned.csv

### **Section d - Target Engineering** ✔️
- [x] **Drop-off Rate - Cách 1:** Rời bỏ tuyệt đối (Absolute Churn)
  - [x] Tính tỷ lệ người chơi dừng hẳn ở từng level
  - [x] Laplace Smoothing cho nhóm mẫu thấp (< 30 users)
  - [x] Phân tách Core Levels vs Long-tail
  
- [x] **Drop-off Rate - Cách 2:** Nản chí sau trận thua (Failure Drop-off)
  - [x] Tính tỷ lệ người chơi tắt game sau trận thua
  - [x] Laplace Smoothing cho nhóm mẫu thấp
  
- [x] **Difficulty Analysis - Cách 3:** Mô hình Heuristic tổng hợp
  - [x] Xây dựng Composite Difficulty Score (kết hợp Fail Rate, Win Rate, Time Played)
  - [x] Phát hiện Hard/Easy Anomalies qua Local Window Filter
  - [x] Xác định 8-10 level có vấn đề ở giai đoạn đầu (Level 1-50)

### **Section e - EDA (Exploratory Data Analysis)** ✔️
- [x] **Univariate Analysis:**
  - [x] Tỷ lệ Thắng/Thua tổng toàn game (63.2% thắng, 36.8% thua)
  - [x] Phân bố hệ điều hành (Android 74%, iOS 20%)
  - [x] Top 5 quốc gia chiếm thị phần cao
  
- [x] **Bivariate Analysis:**
  - [x] Xu hướng Fail Rate theo tiến trình Level
  - [x] Xu hướng Thời gian chơi để thắng theo Level
  
- [x] **Multivariate Analysis:**
  - [x] Phân bố Fail Rate theo OS & Level
  - [x] Thời gian chơi theo Game Mode & Level
  
- [x] **Pattern Recognition:**
  - [x] Phát hiện mô thức chuỗi trận thua trước khi rời bỏ
  - [x] Long-tail Effect: 2.108 level chỉ có 1 người chơi

### **Section f - Data Storytelling & Visualization** ✔️
- [x] Tạo Executive Dashboard toàn diện
- [x] Trình bày Data Narrative: "Hành trình gãy phễu của một Gamer"
- [x] Kết nối các chỉ số kỹ thuật thành câu chuyện sản phẩm
- [x] Đề xuất hành động cụ thể & khuyến nghị sửa chữa

---

## 🚀 Future Enhancements (Chưa Làm)

### **Section g - Statistical Validation & Hypothesis Testing**
- [ ] Kiểm định Chi-square cho các biến categorical
- [ ] ANOVA Analysis: So sánh Fail Rate giữa các OS/Countries
- [ ] Correlation Analysis: Mối quan hệ giữa Level & Play Time
- [ ] T-test: Kiểm định sự khác biệt giữa nhóm user
- [ ] Confidence Intervals cho Drop-off Rates

### **Section i - Feature Engineering**
- [ ] Tạo Feature Time-based: `days_since_first_play`, `session_duration`, `play_frequency`
- [ ] Tạo Feature Behavioral: `total_attempts_per_level`, `personal_best_level`, `streak_length`
- [ ] Tạo Feature Aggregate: `user_lifetime_value`, `engagement_score`, `retention_risk_score`
- [ ] Encoding categorical features (One-Hot, Label Encoding)

### **Section j - Feature Selection**
- [ ] Correlation Matrix Analysis: Tìm multicollinearity
- [ ] Variance Thresholding: Loại bỏ features có variance thấp
- [ ] Mutual Information Analysis: Đánh giá tầm quan trọng feature
- [ ] Recursive Feature Elimination (RFE)

### **Section k - Machine Learning Modeling**
- [ ] **Drop-off Prediction Model:**
  - [ ] Logistic Regression (Baseline)
  - [ ] Random Forest Classifier
  - [ ] Gradient Boosting (XGBoost/LightGBM)
  - [ ] Neural Network (Optional)
  
- [ ] **Difficulty Regression/Classification:**
  - [ ] Multi-class Classification (Easy/Medium/Hard)
  - [ ] Ordinal Regression

### **Section l - Model Evaluation & Validation**
- [ ] Train/Test Split & Cross-Validation
- [ ] Classification Metrics: Precision, Recall, F1-score, ROC-AUC
- [ ] Feature Importance Analysis (Permutation, SHAP)
- [ ] Confusion Matrix & Error Analysis
- [ ] Model Interpretability & Explainability

### **Section m - Sensitivity Analysis & Recommendations**
- [ ] **What-If Scenarios:**
  - [ ] "Nếu hạ độ khó Level 8 đi 15%, sẽ tăng bao nhiêu Drop-off?"
  - [ ] "Nếu tăng Difficulty Cap từ Hard thành Extreme, ảnh hưởng nào?"
  
- [ ] **Dynamic Difficulty Adjustment (DDA) Simulation:**
  - [ ] Mô phỏng việc tự động giảm độ khó khi detect 2 trận thua liên tiếp
  - [ ] Dự đoán impact lên retention rate
  
- [ ] **Strategic Recommendations:**
  - [ ] Optimal difficulty curve design
  - [ ] Priority levels cần fix ngay
  - [ ] Budget allocation: resources cho từng optimization area
  
- [ ] **Dashboard Interactif (Streamlit/Tableau):**
  - [ ] Real-time monitoring level health
  - [ ] What-If simulation tool cho Product team
  - [ ] Alert system cho anomalies

---

## 🛠️ Công Nghệ & Thư Viện Sử Dụng

| Thư Viện | Phiên Bản | Tác Dụng |
|----------|-----------|---------|
| **pandas** | Latest | Xử lý & phân tích dữ liệu tabular |
| **numpy** | Latest | Tính toán khoa học & đại số tuyến tính |
| **matplotlib** | Latest | Trực quan hóa tĩnh (Static plotting) |
| **seaborn** | Latest | Trực quan hóa nâng cao dựa trên matplotlib |
| **plotly** | Latest | Trực quan hóa tương tác (Interactive plotting) |
| **scipy** | Latest | Thống kê và kiểm định giả thuyết |
| **scikit-learn** | Latest | Machine Learning & preprocessing |
| **jupyter** | Latest | Jupyter Notebook environment |
| **streamlit** | Latest | (Tùy chọn) Tạo Dashboard web interactif |

---

## 📈 Kết Quả Chính Được Phát Hiện

### 🔥 Level Có Vấn Đề (Hard Anomalies)

Phát hiện **8-10 level ở giai đoạn đầu game** (Level 1-50) có độ khó bất thường cao so với mạch game lân cận, đặc biệt là:
- **Level 3, 4, 6, 8** - Có tỷ lệ thua cao nhất (~40-43%)
- Cần can thiệp khẩn cấp: hạ độ khó 15-20% hoặc tăng hỗ trợ cho người chơi mới

### 📉 Mô Thức Rời Bỏ (Churn Pattern)

- **63.2%** tỷ lệ thắng tổng toàn game
- **36.8%** tỷ lệ thua tổng toàn game
- Phần lớn user rời bỏ ngay sau **1-2 trận thua liên tiếp** (ngưỡng ức chế cực thấp)
- Cần thiết lập **Dynamic Difficulty Adjustment (DDA)** tự động khi detect chuỗi 2 trận thua

### 🌍 Phân Bố Địa Lý

- **Android:** 74% lượng log (ưu tiên tối ưu hóa)
- **iOS:** 20% lượng log
- **Top quốc gia:** USA, Philippines, India, Brazil

---

## 🔍 Cách Đọc Kết Quả

### Trong Notebook Bạn Sẽ Tìm Thấy:

1. **Phần c1-c5** - Các bước xử lý dữ liệu chi tiết:
   - Loại bỏ duplicates (616 dòng)
   - Xử lý missing values thông minh theo ngữ cảnh
   - Chuẩn hóa data types
   - Giám sát outliers

2. **Phần d1-d3** - Phân tích Drop-off & Difficulty:
   - 2 cách định nghĩa Drop-off rate
   - Laplace Smoothing cho nhóm mẫu thấp
   - Mô hình Heuristic chấm điểm độ khó tổng hợp
   - Phát hiện đột biến cục bộ (Local Window Anomaly)

3. **Phần e & f** - Trực quan hóa & Data Storytelling:
   - Univariate/Bivariate/Multivariate Analysis
   - Executive Dashboard
   - Kế hoạch hành động cụ thể

---

## 💡 Khuyến Nghị Hành Động

Dựa trên phân tích, các hành động tối ưu hóa được đề xuất:

1. **Ngay lập tức (Critical):**
   - Hạ độ khó Level 3, 4, 6, 8
   - Thêm hướng dẫn (Tutorials) cho người chơi mới

2. **Ngắn hạn (High Priority):**
   - Thiết lập cơ chế DDA khi phát hiện 2 trận thua liên tiếp
   - Tăng tài nguyên hỗ trợ ban đầu

3. **Trung hạn (Medium Priority):**
   - Tối ưu hóa cho nền tảng Android (74% traffic)
   - Phân tích sâu hành vi khác biệt theo quốc gia

---

## 📝 Ghi Chú

- **Dữ liệu gốc:** Từ Google Sheets link trong `Test_information.md`
- **Phiên bản Python:** 3.8+
- **Thời gian chạy:** ~5-10 phút cho toàn bộ notebook (tùy máy tính)
- **Kích thước file:** cleaned.csv ~ 15-20 MB

---

## ✉️ Liên Hệ & Hỗ Trợ

Nếu gặp lỗi hoặc có câu hỏi:
- Kiểm tra `requirements.txt` đã cài đặt đủ không
- Xóa cache Jupyter: `jupyter cache purge`
- Khởi động lại kernel: `Kernel` → `Restart & Clear Output`