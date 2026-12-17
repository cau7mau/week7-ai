# Báo cáo bài tập tuần 7

## 1. Mục tiêu

Thực hành các cách để AI học và suy luận theo nội dung slide. Bài gồm mô hình có giám sát, không giám sát, tăng cường và mạng nơ-ron.

## 2. Môi trường chạy

- Python 3.15
- NumPy 2.5.4
- pandas 3.1.1
- scikit-learn 1.10.0
- matplotlib 3.11.2
- Dữ liệu và seed được giữ theo bộ mã nguồn được cung cấp.

## 3. Kết quả thực nghiệm

| Bài | Nội dung | Kết quả chính |
|---|---|---|
| 01 | Hồi quy tuyến tính | RMSE 0.71, R² 0.897, dự đoán 6.6 điểm với 6 giờ học và vắng 1 buổi |
| 02 | Hạ gradient | w = 0.873, b = 0.915, MSE cuối khoảng 0.652 |
| 03 | Hồi quy logistic | Accuracy 0.867, xác suất đậu với 6 giờ học là 0.976 |
| 04 | k-NN viết từ đầu | Accuracy 0.978 trên Iris |
| 05 | Cây quyết định | Accuracy 0.933 trên Iris |
| 06 | k-means viết từ đầu | Hội tụ sau 8 vòng, kích thước cụm 50, 60, 40 |
| 07 | Q-learning | Học được chính sách đi từ góc trên trái đến đích và tránh bẫy |
| 08 | Perceptron | AND và OR đạt 1.00, XOR đạt 0.50 vì không thể tách tuyến tính |
| 09 | Lan truyền tới/ngược | p = 0.542, loss = 0.210 |
| 10 | MLP viết từ đầu | Giải XOR, dự đoán khoảng [0.02, 0.98, 0.98, 0.03] |
| 11 | So sánh trên make_moons | Logistic 0.908, k-NN 0.950, cây 0.908, MLP 0.942 trên test |
| 12 | MLP nhận dạng chữ số | Train accuracy 1.000, test accuracy 0.976 |
| 13 | Tích chập Sobel | Ảnh 8×8 tạo bản đồ đặc trưng 6×6 |
| 14 | Điều chuẩn MLP | Không điều chuẩn 0.850, weight decay 0.858, early stopping 0.800 trên test |

## 4. Nhận xét

- Mô hình tuyến tính phù hợp với quan hệ gần tuyến tính và dễ diễn giải.
- k-NN và MLP xử lý tốt dữ liệu phi tuyến trong thí nghiệm make_moons. k-NN đạt kết quả test cao nhất trong lần chạy này.
- Perceptron một lớp không giải được XOR. MLP có lớp ẩn đã học được quan hệ này.
- MLP nhận dạng chữ số đạt độ chính xác test cao, nhưng accuracy train bằng 1.0 cho thấy cần theo dõi nguy cơ quá khớp.
- Weight decay cải thiện nhẹ kết quả test trong thí nghiệm điều chuẩn. Hiệu quả của mỗi phương pháp phụ thuộc dữ liệu và cách chia tập.

## 5. Kết luận

Các chương trình đã chạy thành công. Kết quả cho thấy việc chọn phương pháp cần dựa trên loại dữ liệu, nhãn, độ phi tuyến, yêu cầu giải thích và nguy cơ quá khớp. Mã nguồn, dữ liệu, kết quả và hướng dẫn chạy được đặt trong cùng một thư mục để thuận tiện kiểm tra.
