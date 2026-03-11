# Diamond Price Prediction Project

Dự án này tập trung vào việc phân tích và xây dựng các mô hình học máy để dự đoán giá kim cương dựa trên các đặc tính vật lý (carat, kích thước) và chất lượng (cut, color, clarity).

## 1. Tổng quan dự án
- **Mục tiêu:** Xây dựng mô hình dự báo giá trị kim cương với độ chính xác cao.
- **Dữ liệu:** Tập dữ liệu gồm hơn 50,000 mẫu kim cương với các thuộc tính như trọng lượng (carat), chất lượng chế tác (cut), màu sắc (color), độ trong (clarity) và các thông số kích thước (x, y, z).

## 2. Các bước thực hiện
### Làm sạch và tiền xử lý dữ liệu
- Xử lý các giá trị thiếu (missing values) và loại bỏ dữ liệu trùng lặp.
- Xử lý các giá trị bất thường (outliers), ví dụ: loại bỏ các kim cương có kích thước bằng 0 hoặc các giá trị không hợp lý (x, y, z > 30).
- Mã hóa dữ liệu phân loại (Ordinal Encoding) cho các cột có thứ bậc như `cut`, `color`, `clarity`.

### Phân tích dữ liệu (EDA)
- Sử dụng Matplotlib và Seaborn để trực quan hóa phân phối giá (Price distribution) và mối tương quan giữa các thuộc tính.
- Phân tích sự ảnh hưởng của trọng lượng (carat) đến giá trị cuối cùng.

### Huấn luyện mô hình
Dự án thực nghiệm với nhiều thuật toán hồi quy khác nhau:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor (Cho kết quả tốt nhất)
- XGBoost Regressor
- K-Neighbors Regressor

### Triển khai (Deployment)
- Xây dựng Web App bằng giao diện HTML đơn giản và backend Flask để người dùng có thể nhập thông số và nhận dự báo giá ngay lập tức.
- Tích hợp PySpark (`spark.ipynb`) để xử lý dữ liệu quy mô lớn (Big Data).

## 3. Cài đặt và sử dụng
1. Cài đặt thư viện: `pip install -r requirements.txt`
2. Chạy ứng dụng Flask: `python app.py`
3. Truy cập địa chỉ `http://127.0.0.1:5000` trên trình duyệt.

## 4. Công nghệ sử dụng
- **Ngôn ngữ:** Python
- **Thư viện:** Pandas, NumPy, Scikit-learn, XGBoost, Flask
- **Big Data:** PySpark
- **Trực quan hóa:** Matplotlib, Seaborn
