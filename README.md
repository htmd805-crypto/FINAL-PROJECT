# Phân Loại URL Độc Hại bằng Machine Learning (Random Forest)

Dự án này sử dụng mô hình học máy để phân loại các liên kết (URL) thành hai loại: **Lành tính (Benign)** và **Độc hại (Malicious)**. Đây là một công cụ hỗ trợ phát hiện các cuộc tấn công lừa đảo (Phishing) hoặc phân tán mã độc qua đường dẫn web.

## 📌 Quy Trình Xử Lý (Pipeline)
Mô hình thực hiện quy trình qua 4 bước chính:
1.  **Tiền xử lý:** Làm sạch dữ liệu, xóa các dòng trùng lặp trong tập dữ liệu URL.
2.  **Trích xuất đặc trưng (Vectorization):** Sử dụng `TfidfVectorizer` để biến đổi các chuỗi ký tự URL thành ma trận số học dựa trên tần suất xuất hiện của các từ/ký tự.
3.  **Huấn luyện:** Sử dụng thuật toán `Random Forest` với 100 cây quyết định để học cách phân biệt URL "xấu" và "tốt".
4.  **Đánh giá:** Kiểm tra mô hình trên tập dữ liệu độc lập để tính toán Accuracy, Precision, Recall và AUC-ROC.



## 📂 Lưu Trữ Mô Hình
Mô hình và bộ chuyển đổi được lưu trữ trên Google Drive để tái sử dụng mà không cần huấn luyện lại:
-   **Đường dẫn lưu:** `/content/drive/MyDrive/NMNNHTT/`
-   **File mô hình:** `model.pkl` (Lưu biến `rf`)
-   **File bộ chuyển đổi:** `vectorizer.pkl` (Lưu biến `vectorizer`)

## 🛠 Thư Viện Yêu Cầu
Môi trường chạy tốt nhất trên Google Colab với các thư viện:
-   `pandas`: Xử lý bảng dữ liệu.
-   `scikit-learn`: Xây dựng và đánh giá mô hình ML.
-   `matplotlib` & `seaborn`: Vẽ biểu đồ ma trận nhầm lẫn (Confusion Matrix) và đường cong ROC.
-   `pickle`: Đóng gói và lưu trữ mô hình.

## 🚀 Hướng Dẫn Chạy Code

### 1. Huấn luyện và Lưu
Đảm bảo  đã Mount Drive thành công. Sau khi chạy các cell huấn luyện, sử dụng đoạn code sau để lưu:
```python
import pickle
# Lưu mô hình rf và bộ vectorizer
with open("/content/drive/MyDrive/NMNNHTT/model.pkl", 'wb') as f:
    pickle.dump(rf, f)
with open("/content/drive/MyDrive/NMNNHTT/vectorizer.pkl", 'wb') as f:
    pickle.dump(vectorizer, f)

## Để kiểm tra một URL lạ có an toàn hay không:
# Tải mô hình đã lưu
model = pickle.load(open("/content/drive/MyDrive/NMNNHTT/model.pkl", 'rb'))
vec = pickle.load(open("/content/drive/MyDrive/NMNNHTT/vectorizer.pkl", 'rb'))

# Dự đoán
url = ["example-malicious-link.com"]
url_transformed = vec.transform(url)
prediction = model.predict(url_transformed)
print(f"Kết quả dự đoán: {prediction}")