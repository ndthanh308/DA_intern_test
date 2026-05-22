# **Game Data Analytics\_Homework Assignment**

## **BỐI CẢNH**

Bạn được cung cấp một tập dữ liệu của một game gồm thông tin về tiến trình chơi của người chơi (user) qua các cấp độ (level).

Mục tiêu của bài toán là phân tích và xác định các level chơi có vấn đề và đưa ra cách trực quan hóa phù hợp để theo dõi các vấn đề đó.

Bạn có thể sử dụng bất kỳ ngôn ngữ lập trình, công cụ phân tích hoặc visualization (Python, SQL, BI tools, notebook, dashboard tools, v.v.).

## **DỮ LIỆU**

#### **Link bảng dữ liệu:**

[https://docs.google.com/spreadsheets/d/1MSXxipusO3zOCqR3L0TNAMHH6uWGvAZsJNmJdOW-FqA/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1MSXxipusO3zOCqR3L0TNAMHH6uWGvAZsJNmJdOW-FqA/edit?usp=sharing)

#### **Mô tả các trường dữ liệu:**

| Số thứ tự | Tên cột | Ý nghĩa |
| ----- | ----- | :---- |
| 1 | user\_id | Id của user |
| 2 | event\_timestamp | Timestamp của event, đơn vị micro giây |
| 3 | batch\_event\_index | Nếu 2 event của cùng một user có cùng timestamp thì event nào có batch\_event\_index cao hơn thì event đó xảy ra sau |
| 4 | event\_name | Tên của event |
| 5 | app\_version | Version của ứng dụng |
| 6 | session\_id | Id của session mà user chơi game |
| 7 | time\_played | Thời gian (đơn vị giây) mà user đã chơi level đó |
| 8 | country | Quốc gia |
| 9 | level | Level |
| 10 | is\_success | True nếu user chơi thắng level |
| 11 | game\_mode | Chế độ chơi game |
| 12 | device\_category | Loại thiết bị được sử dụng |
| 13 | mobile\_brand\_name | Thương hiệu của thiết bị |
| 14 | operating\_system | Hệ điều hành của thiết bị |

---

## **YÊU CẦU**

### **1\. Phân tích khám phá dữ liệu (Exploratory Data Analysis)**

#### **Mục tiêu**

Hiểu được sơ bộ tập dữ liệu và các vấn đề liên quan của nó.

#### **Yêu cầu**

* Hiểu rõ ý nghĩa các trường dữ liệu.  
* Kiểm tra có điều gì bất thường trong tập dữ liệu không.  
* Thống kê tổng quan những thông tin của dữ liệu.

---

### **2\. Phân tích tỉ lệ bỏ chơi (Drop-off) theo cấp độ (Level)**

#### **Mục tiêu**

Xác định được level có tỉ lệ user bỏ chơi cao cũng như level giữ chân user tốt.

#### **Yêu cầu**

* Tự định nghĩa một hoặc nhiều chỉ số để đo tỉ lệ bỏ chơi theo level.  
* Tính toán các chỉ số này cho toàn bộ các level.  
* So sánh giữa các cách định nghĩa khác nhau, mỗi cách định nghĩa có những ưu nhược điểm gì, có vấn đề gì cần cân nhắc.

---

### **3\. Phân tích Độ khó của Level**

#### **Mục tiêu**

Xác định level nào khó hoặc dễ bất thường.

#### **Yêu cầu**

* Tự định nghĩa một hoặc nhiều chỉ số để đo độ khó của một level.  
* Tính toán các chỉ số này cho toàn bộ các level.  
* So sánh giữa các cách định nghĩa khác nhau, mỗi cách định nghĩa có những ưu nhược điểm gì, có vấn đề gì cần cân nhắc.

---

### **4\. Trực quan hóa**

Trực quan hóa các kết quả đã tính toán ở trên theo cách dễ quan sát và dễ theo dõi nhất (theo tổng quát hoặc theo từng thiết bị, quốc gia, hệ thống cụ thể).

Bạn có thể sử dụng công cụ mà mình thành thạo nhất.

---

# **YÊU CẦU BÀI NỘP**

Bao gồm:

* Source code, notebook, file visualization.  
* Một bài báo cáo ngắn giải thích và trình bày cách làm.

