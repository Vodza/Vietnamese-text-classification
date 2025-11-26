==============================================================================
            HƯỚNG DẪN CÀI ĐẶT VÀ CHẠY DỰ ÁN PHÂN LOẠI VĂN BẢN
==============================================================================

1. GIỚI THIỆU
-------------
Dự án này thực hiện phân loại văn bản tiếng Việt tự động vào 18 chủ đề (Thể thao, 
Công nghệ, Pháp luật,...) sử dụng thuật toán học máy Naive Bayes và kỹ thuật 
trích xuất đặc trưng TF-IDF.

2. YÊU CẦU HỆ THỐNG
-------------------
- Python 3.x
- Môi trường chạy: Google Colab (khuyên dùng vì code gốc tối ưu cho Colab) 
  hoặc Jupyter Notebook trên máy cục bộ.

3. CÀI ĐẶT THƯ VIỆN
-------------------
Nếu chạy trên máy cục bộ (Local), bạn cần cài đặt các thư viện sau:
(Lưu ý: Trên Google Colab, bạn có thể chạy cell cài đặt có sẵn trong file notebook)

   pip install scikit-learn
   pip install underthesea
   pip install regex

4. CHUẨN BỊ DỮ LIỆU (DATASET)
-----------------------------
Bước 1: Tải bộ dữ liệu mẫu (news_categories) tại link sau:
   https://drive.google.com/file/d/1jbXbSCFyhHQkqwLsVfLf7G6Wlu6p3Jqp/view?usp=sharing

Bước 2: Cấu trúc thư mục
   - Nếu dùng Google Colab:
     + Tạo thư mục tên "Data" trong Google Drive của bạn.
     + Upload file "news_categories.zip" vào thư mục "Data" đó.
     + Đường dẫn mặc định trong code: /content/drive/MyDrive/Data/news_categories.zip

   - Nếu dùng Máy cục bộ (Local):
     + Đặt file "news_categories.zip" cùng thư mục với file notebook.
     + Cần sửa lại đường dẫn trong code dòng "!unzip..." cho phù hợp.

5. HƯỚNG DẪN CHẠY CHƯƠNG TRÌNH
------------------------------
Mở file "PhanLoaiVanBan.ipynb" và thực thi các cell theo thứ tự từ trên xuống dưới:

   A. Giai đoạn Tiền xử lý (Preprocessing):
      - Cell "Giải nén GG Drive": Kết nối Drive để lấy dữ liệu.
      - Cell "Giải nén file data": Giải nén file zip thành "news_categories.txt".
      - Cell "Thống kê...": Xem phân bố dữ liệu.
      - Cell "loại stopword...": Tạo file "stopwords.txt" và "news_categories.prep".
      - Cell "Chia tập train/test": Tách dữ liệu huấn luyện (80%) và kiểm thử (20%).

   B. Giai đoạn Huấn luyện (Training):
      - Cell "Thuật toán Naive Bayes":
        + Thực hiện vector hóa văn bản (TF-IDF).
        + Train mô hình MultinomialNB.
        + Kết quả: Mô hình được lưu vào thư mục "models/naive_bayes.pkl".

   C. Giai đoạn Đánh giá (Evaluation):
      - Cell "Xem kết quả trên từng nhãn": Hiển thị Precision, Recall, F1-score 
        và độ chính xác tổng thể (khoảng 83%).

   D. Giai đoạn Dự đoán (Prediction/Demo):
      - Chạy các cell cài đặt thư viện `underthesea` và các hàm xử lý tiếng Việt.
      - Tại cell cuối cùng ("Nhập sự lựa chọn của bạn"):
        + Nhập 1: Để gõ trực tiếp văn bản cần phân loại.
        + Nhập 2: Để upload file .txt chứa nội dung cần phân loại.

6. LƯU Ý QUAN TRỌNG
-------------------
- Nếu chạy Local, hãy comment (vô hiệu hóa) các dòng code liên quan đến 
  `google.colab` và `drive.mount`.
- Mô hình đã train sẽ được lưu tại thư mục "models". Nếu muốn train lại từ đầu, 
  hãy xóa file .pkl cũ hoặc chạy lại cell Training.