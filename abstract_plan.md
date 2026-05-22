# GAME DATA ANALYTICS WORKFLOW

---

# 1/ Tạo file notebook: `eda.ipynb`

## --> dùng để trình bày các section:

- Tạo mục lục trước  
- Trình bày sơ bộ workflow của notebook  
  (để giám khảo dễ đọc, dễ theo dõi, như kiểu preface á)

--> 2 cell markdown

---

# a/ Tổng quan bài toán

## Trình bày:

- Business Understanding

- What is the objective?

- What decision will this analysis support?

- What is the target variable?

--> theo như yêu cầu trong file `.md` thì ở đây có 2 target là:

- "Phân tích tỉ lệ bỏ chơi (Drop-off) theo cấp độ (Level)"
- "Phân tích Độ khó của Level"

--> ở section này bạn chỉ cần trình bày là có 2 target này thôi  
(và bài toán ở đây là classification)

--> còn phần:

> "Tự định nghĩa một hoặc nhiều chỉ số để đo"

thì chúng ta sẽ làm ở section phía sau  
(sau khi EDA và trực quan hóa)

---

## Yêu cầu trình bày

- Trình bày cell markdown đẹp
- Chuyên nghiệp
- Dễ nhìn
- Dễ đọc

---

# b/ Hiểu dữ liệu

## Yêu cầu:

- Lập một cell python riêng dành cho việc import thư viện
- Một cell python riêng dành cho việc viết helper function dùng cho (nếu cần)

---

## Lập các cell python kiểm tra cơ bản

### Inspect:

- dataset shape
- column names
- data types
- missing values
- duplicate rows
- unique values
- memory usage
- target distribution

---

## Typical operations:

```python
head()
info()
describe()
value_counts()
isnull()
duplicated()
```

---

## Goals:

- understand the structure of the dataset
- identify numerical/categorical/datetime columns
- detect suspicious data issues early

---

## Important checks:

- inconsistent formats
- impossible values
- columns with too many missing values
- high-cardinality categorical variables
- imbalanced target classes

---

## Yêu cầu bổ sung

- Lập bảng mô tả lại dữ liệu (raw) ban đầu
- Bổ sung thêm:
  - cột loại biến (phân loại hay số)
  - kiểu giá trị (string, int, float, ...)

--> cell markdown

---

## Ghi chú dữ liệu

- Lập cell markdown ghi chú lại những điểm bất thường

---

# c/ Làm sạch dữ liệu

This is one of the most important stages.

The objective is to improve data quality before analysis or modeling.

---

## Xử lý:

- dữ liệu bất thường
- dữ liệu thiếu
- dữ liệu sai
- dữ liệu vô lý

---

## Yêu cầu:

- Lập các cell python
- Lập các cell markdown trình bày

---

# c1. Handle Missing Values

## Analyze:

- percentage of missing values
- missing patterns
- whether missingness is random or systematic

---

## Possible strategies:

- drop rows
- drop columns
- fill with mean/median/mode
- interpolation
- forward/backward fill
- predictive imputation

---

## Lưu ý:

- Avoid blindly filling missing values without understanding their meaning

---

## Yêu cầu:

- Tùy trường hợp, tùy biến mà chọn cách xử lý phù hợp
- Cần phải mô tả kỹ thuật và giải thích lựa chọn kỹ thuật của mình
- Đánh giá trade-off
- Phân tích ưu nhược điểm

---

# c2. Remove Duplicates

## Check:

- exact duplicates
- duplicated IDs
- duplicated transactions/events

---

## Lưu ý:

- Remove duplicates carefully to avoid losing important repeated events

---

# c3. Fix Data Types

## Examples:

- numeric stored as strings
- dates stored as objects
- categorical variables incorrectly interpreted

---

## Convert data types properly:

- datetime
- integer
- float
- categorical

---

# c4. Standardize Inconsistent Values

## Examples:

- Male / male / M
- VN / Vietnam
- Yes / Y / TRUE

---

## Yêu cầu:

- Standardize formats and naming conventions

---

# c5. Detect and Handle suspected Outliers

## Methods:

- IQR method
- Z-score
- boxplot analysis
- domain knowledge

---

## Important:

- Suspected Outliers are not always errors
- Sometimes they contain valuable business signals

---

## Handle carefully:

- remove
- cap
- transform
- investigate separately

---

## Output:

- lưu data cleaned thành:

```text
cleaned.csv
```

---

## Mục đích:

Chuẩn bị cho bước tiếp theo:

- Analysis
- Tạo biến target:
  - drop-off
  - difficulty (của level đó)

---

# d/ Tạo biến mục tiêu drop-off và difficulty

## Theo đề bài:

Chúng ta tự định nghĩa 2 cách tiếp cận cho mỗi target.

---

## Biến drop-off (Target 1)

### Định nghĩa:
- Binary variable: YES (1) hoặc NO (0)
- YES = người chơi bỏ chơi level
- NO = người chơi tiếp tục chơi

### Cách xây dựng:
- **Approach 1**: Based on `is_success` - nếu failed thì coi là drop-off signal
- **Approach 2**: Based on next session behavior - xem user có quay lại level đó hay không

---

## Biến difficulty (Target 2)

### Định nghĩa:
- Ordinal categorical: 0 (Easy) | 1 (Medium) | 2 (Hard)
- Thể hiện độ khó thực tế của mỗi level

### Cách xây dựng:
- **Approach 1**: Based on success rate - thấp = khó
- **Approach 2**: Based on time_played + success_rate combination - kết hợp thời gian + tỷ lệ thành công

---

## Nguyên tắc chọn công thức

> **Dùng công cụ, phương pháp đúng cho đúng vấn đề**
> - Không "dùng dao mổ trâu để xẻ thịt gà"
> - Giải thích: intuition, logic, domain knowledge
> - Tránh quá phức tạp nếu heuristic đơn giản giải quyết được

---

## Yêu cầu tính toán

- Tính toán cả 4 chỉ số (drop_off_v1, drop_off_v2, difficulty_v1, difficulty_v2) cho toàn bộ levels
- Ghi chú: Định nghĩa chi tiết từng công thức ở cells nhận xét

---

# d.5. Validation & Comparison

## So sánh các cách định nghĩa

Sau khi tính toán, tạo cell comparison để:

### Phân tích khác biệt:
- Tạo bảng so sánh side-by-side: levels được phân loại giống/khác nhau ở hai cách nào?
- Visualize sự khác biệt qua scatter plot hoặc heatmap

### Đánh giá ưu nhược điểm:
- **Approach 1**: Ưu điểm / Nhược điểm / Trade-off
- **Approach 2**: Ưu điểm / Nhược điểm / Trade-off
- Kết luận: Cách nào phù hợp hơn cho phân tích? Tại sao?

### Assumption checking:
- Các giả định đằng sau mỗi định nghĩa là gì?
- Giả định này có hợp lý không?
- Có edge cases nào cần lưu ý?

---

## Output:

Sau bước này sẽ có thêm 4 cột:

- `drop_off_v1`, `drop_off_v2`
- `difficulty_v1`, `difficulty_v2`

Lưu file: `cleaned_with_targets.csv`

---

## Ghi chú:

- Kỳ vọng: Sau khi EDA (phần e phía dưới), có thể quay ngược lên điều chỉnh định nghĩa nếu cần
- Các định nghĩa này là "working definitions" - có thể tinh chỉnh dựa trên khám phá dữ liệu

---

# e/ EDA & Statistical Validation

# Exploratory Data Analysis (EDA)

EDA is the process of deeply understanding patterns, distributions, relationships, and anomalies in the data.

**EDA is NOT just plotting many charts** — combine visual inspection with statistical reasoning.

---

## EDA should answer:

- What patterns exist?
- What relationships exist?
- What anomalies exist?
- **Are these differences statistically significant or just noise?**
- What hypotheses can be formed?
- What business insights appear?

---

## Nguyên tắc:

> **Kết hợp visualization + thống kê mô tả + kiểm định thống kê (khi cần)**
> - Visualization: see patterns quickly
> - Descriptive stats: quantify patterns (mean, median, std, quantiles)
> - Statistical tests: validate hypotheses (only when necessary & appropriate)
> - Tránh lạm dụng: dùng test thống kê chỉ khi thực sự cần, không "dùng đại"

---

# e1. Univariate Analysis

---

## Yêu cầu:

- Phân tích các biến khác biến target
- Với 4 biến target:
  - phân tích side-by-side giữa 1 và 2
  - để thấy sự khác nhau

---

## Mục đích:

Bổ sung cho phần:

- nhận xét sự khác nhau
- phân tích ưu nhược điểm
- trade-off từng cách

---

## Analyze one variable at a time

---

# Numerical Variables

## Analyze:

- distribution
- center
- spread
- skewness
- kurtosis

---

## Visualizations:

- histogram
- KDE plot
- boxplot
- violin plot

---

## Statistics:

- mean
- median
- variance
- standard deviation
- quantiles

---

## Goals:

- understand distributions
- detect skewness
- identify outliers
- check normality assumptions

---

# Categorical Variables

## Analyze:

- frequencies
- proportions
- dominant categories
- rare categories

---

## Visualizations:

- bar chart
- countplot
- pie chart (limited usage)

---

## Goals:

- understand category balance
- detect sparse categories
- identify encoding issues

---

# e2. Bivariate Analysis

## Analyze relationships between two variables

---

# Numerical vs Numerical

## Methods:

- scatter plots
- correlation analysis
- regression line visualization

---

## Goals:

- detect linear/nonlinear relationships
- identify clusters
- identify trends

---

# Numerical vs Categorical

## Methods:

- grouped statistics
- boxplots
- violin plots

---

## Goals:

- compare distributions between groups
- identify group differences

---

# Categorical vs Categorical

## Methods:

- contingency tables
- crosstab
- heatmaps

---

## Goals:

- analyze associations between categories

---

## Gợi ý:

Groupby theo:

- level
- user_id
- country
- game_mode
- ...

Tùy vào những phân tích trước đó

---

# e3. Multivariate Analysis

## Analyze interactions among multiple variables simultaneously

---

## Methods:

- pairplots
- correlation heatmaps
- PCA
- clustering visualization
- dimensionality reduction

---

## Goals:

- identify hidden structures
- detect multicollinearity
- understand feature interactions

---

## Yêu cầu:

- Dựa theo kết quả output
- Dựa theo biểu đồ
- Tạo cell markdown nhận xét bên dưới

---

## Cuối cùng:

Tạo 1 cell markdown tổng kết lại những insight đáng chú ý

---

# f/ Data Visualization

## Mục tiêu

Đây chính là tiền đề cho task:

```text
2/ Tạo interactive dashboard
```

---

## Ý tưởng

Thay vì:

- phân tích đơn biến
- đa biến
- insight rời rạc

như phần EDA phía trên

---

## Chúng ta sẽ:

Dựa trên những khám phá được tìm thấy ở mục:

```text
e/ EDA
```

để tạo:

- data storytelling
- biểu đồ
- trực quan
- insight liên kết với nhau
- bổ trợ phân tích cho nhau

---

# Visualization is used to:

- communicate findings
- support decisions
- explain trends
- create data storytelling

---

# Choose visualizations based on analytical goals

---

# Common chart types

# Distribution

- histogram
- KDE
- boxplot

---

# Comparison

- bar chart
- grouped bar chart

---

# Trend / Time Series

- line chart
- area chart

---

# Relationship

- scatter plot
- bubble chart

---

# Composition

- stacked bar chart
- treemap

---

# Correlation

- heatmap

---

# Good visualization principles

- clarity
- readability
- minimal clutter
- correct scales
- proper labels
- meaningful titles

---

# Important

Avoid misleading visualizations

---

## Statistical Validation (Integrated with Visualization)

Khi presentation insights, combine visualization với statistical measures:

### Descriptive Statistics:
- mean, median, std, quantiles (giúp hiểu distribution)
- skewness, kurtosis (phát hiện asymmetry)

### Statistical Tests (khi cần):
- **Chi-square test**: comparing category distributions (e.g., drop-off rate across levels)
- **ANOVA / Kruskal-Wallis**: comparing numerical distributions across groups
- **Correlation analysis**: relationship strength between variables
- **Principle**: Chỉ dùng test khi câu hỏi cụ thể cần trả lời, không "dùng test vì test"

---

# g/ Predictive Modeling & Sensitivity Analysis (Optional)

## Mục tiêu:

Sử dụng machine learning để trả lời câu hỏi: 

> "Nếu feature X thay đổi, thì target (drop-off / difficulty) sẽ thay đổi thế nào? Biên độ thay đổi là bao nhiêu?"

---

## Khi nào cần dùng:

- Khi EDA / storytelling đã phát hiện relationships rõ ràng
- Cần định lượng **causal effect** hoặc **predictive power** của features
- Muốn hiểu feature importance cho business decision

---

## Khi nào KHÔNG cần dùng:

- Nếu descriptive analysis + visualization đã trả lời đủ câu hỏi
- Nếu data không đủ hoặc quá phức tạp
- Nếu interpretability bị hy sinh quá nhiều

---

## Workflow (nếu thực hiện):

### 1. Feature Engineering (nếu cần)
   - Tạo features có ý nghĩa business (không "feature for feature sake")
   - Ví dụ: success_rate per level, avg_time_played, user activity proxy, ...

### 2. Simple Model (Prefer)
   - **Logistic Regression** cho drop-off classification: easy to interpret, see feature coefficients
   - **Decision Tree / Random Forest** cho difficulty classification: feature importance visualization
   - Tránh overengineering: linear model đã đủ nếu patterns rõ ràng

### 3. Sensitivity Analysis
   - Feature importance: "Cái feature nào ảnh hưởng nhất tới target?"
   - Partial dependence plot: "Feature X tăng lên, target thay đổi theo kiểu nào?"
   - SHAP values (optional nếu cần advanced explanation)

### 4. Interpretation
   - Translate model insights sang business language
   - Example: "Levels với success_rate < 30% có 3x cao khả năng user drop-off"

---

## Nguyên tắc:

> **Interpretability > Accuracy** trong context này
> - Business cần hiểu TẠI SAO, không chỉ WHAT
> - Simple model với clear insights > Complex model với black box

---

## Output:

- Model artifact (pickle / joblib)
- Feature importance visualization
- Sensitivity analysis plots
- Business interpretation (ở section m)

---

## m/ Insight Generation & Data Storytelling

The final goal is not just analysis.

---

# The goal is:

- generate insights
- explain why patterns happen
- recommend actions
- support decisions

---

# Good insight format

- Observation
- Explanation
- Business impact
- Recommended action

---

# Example

> “Mobile users generate higher spending but lower retention compared to desktop users, suggesting friction in the long-term mobile experience.”

---

# Focus on:

- actionable insights
- causal reasoning
- business relevance
- clarity of communication

---

## Ghi chú:

Với việc đã tạo ra mô hình học máy ta có thể đưa ra nhiều insight hơn.

---

## Yêu cầu cuối section

Tạo cell tổng hợp lại:

- những insight giá trị
- insight đắt giá

và trình bày chúng theo cách:

```text
data storytelling chuyên nghiệp
```

---

# 2/ Tạo Interactive Analytics Dashboard

## Mục tiêu:

Xây dựng **1 unified Analytics Dashboard** để giúp doanh nghiệp:
- Identify problematic levels (drop-off cao / difficulty bất thường)
- Monitor KPIs theo level, country, device, game_mode
- Support data-driven decisions về level design / difficulty balancing

---

## Yêu cầu:

- File: `app.py` (Streamlit)
- Deploy: Streamlit Cloud
- **Chỉ 1 dashboard** - tập trung vào analytics purpose, không chia thành nhiều loại

---

## Thiết kế Dashboard:

### Section 1: KPI Overview
- Total levels, average success_rate, average drop-off_rate
- Distribution charts: drop-off by target definition, difficulty by target definition

### Section 2: Level Analysis
- Table: Levels ranked by problem indicators (high drop-off, unusual difficulty)
- Side-by-side comparison: 2 định nghĩa drop-off vs 2 định nghĩa difficulty
- Filters: by country, device_category, game_mode

### Section 3: Sensitivity & Feature Impact (if modeling done)
- Feature importance visualization
- Partial dependence plots: "How does feature X affect target?"

### Section 4: Insights & Recommendations
- Summary text of key findings
- Recommended actions for level balancing

---

## Nguyên tắc thiết kế:

> **Clarity > Fancy Effects**
> - Giám khảo cần nhìn rõ vấn đề ngay lập tức
> - Không scatter plot quá nhiều - focus vào key metrics
> - Filters phải dễ sử dụng và responsive

---

## Kỹ thuật:

- Streamlit: column layout, filtering, caching
- Visualization: plotly (interactive), matplotlib (static details)
- Data: load cleaned CSV, compute metrics trên the fly hoặc pre-compute

---

# 3/ Hoàn thiện README.md

## Bao gồm:

- cách clone github
- cách tạo môi trường
- cách chạy file `.ipynb`
- cách chạy interactive dashboard `.py`

---

## Có thể bổ sung:

- localhost setup
- local run guide

---

# 4/ Hoàn thiện Report

## Nội dung:

- **Executive Summary**: Vấn đề, phương pháp, kết quả chính (1-2 trang)
- **Methodology**: 
  - Data preparation approach
  - How 2 definitions of drop-off / difficulty were created
  - Comparison rationale
  - Statistical methods used (if any)
- **Key Findings**:
  - Levels with high drop-off
  - Levels with unusual difficulty
  - Feature relationships (from modeling, if done)
- **Recommendations**: Actionable suggestions for game design team
- **Appendix**: Technical details, assumptions, limitations

---

## Format:

- PDF hoặc HTML (generate từ Jupyter notebook export)
- Visual-heavy: charts từ section e, f, g
- Concise writing: tối đa 8-10 trang

---

# 5/ Final Checklist

✅ **Notebook (eda.ipynb)**
- [ ] TOC + Workflow overview
- [ ] Problem framing (section a)
- [ ] Data inspection + notes (section b)
- [ ] Data cleaning + validation (section c)
- [ ] Target creation + comparison (section d)
- [ ] EDA + statistical validation (section e)
- [ ] Visualizations + storytelling (section f)
- [ ] Modeling + sensitivity analysis (section g, optional)
- [ ] Insights summary (section m)

✅ **Dashboard (app.py)**
- [ ] KPI overview section
- [ ] Level analysis with filters
- [ ] Comparison: 2 definitions side-by-side
- [ ] Feature impact (if modeling done)
- [ ] Clean UI, easy navigation

✅ **Report**
- [ ] Executive summary
- [ ] Methodology transparent
- [ ] Findings actionable
- [ ] Recommendations clear

✅ **README.md**
- [ ] Setup instructions
- [ ] How to run notebook
- [ ] How to run dashboard
- [ ] Dependencies listed

---

# 6/ Nguyên tắc xuyên suốt

> **"Dùng đúng công cụ cho đúng vấn đề"**

## Cụ thể:

1. **Statistical tests**: Chỉ dùng khi cần validate hypothesis, không "test vì test"
2. **Machine Learning**: Chỉ dùng để giải quyết problem của business, không complexity vì complexity
3. **Visualization**: Chỉ vẽ charts có ý nghĩa, không "vẽ vì đẹp"
4. **Definitions (drop-off, difficulty)**: Căn bản vào domain knowledge + data reality, không arbitrary
5. **Dashboard**: Focus vào problem-solving, không feature-bloating

---

## Tóm tắt:

- **Hiệu quả** (Effectiveness) > Phức tạp (Complexity)
- **Giải thích được** (Interpretable) > Black box
- **Hướng hành động** (Actionable) > Thông tin vô định
- **Khoa học** (Rigorous) > Tùy tiện (Ad-hoc)

---

# Lưu ý cuối cùng

> Abstract plan chỉ là sườn ban đầu.
> 
> Có thể thay đổi, điều chỉnh theo:
> - Diễn biến thực tế của data
> - Output từ từng bước
> - Thời gian, resource constraints
> 
> **Linh hoạt nhưng có chiến lược.** ✅