# Bài tập tuần 7 - AI hoạt động như thế nào?

## Nội dung

Thư mục này gồm 14 chương trình thực hành theo slide buổi 7, kèm dữ liệu và kết quả chạy. Các chương trình minh họa hồi quy, phân loại, phân cụm, học tăng cường, perceptron, lan truyền ngược, MLP, CNN và điều chuẩn.

## Cài đặt

Yêu cầu Python 3.10 trở lên và các thư viện trong `requirements.txt`.

```powershell
python -m pip install -r requirements.txt
```

## Chạy chương trình

Mở PowerShell tại thư mục gốc của bài nộp rồi chạy:

```powershell
python code/01_linreg.py
python code/02_gradient_descent.py
# ...
python code/14_regularization.py
```

Dữ liệu được đọc từ thư mục `data/`, vì vậy cần chạy lệnh tại thư mục gốc này.

## Kết quả

Kết quả đầy đủ nằm trong `results.txt`. Tóm tắt và nhận xét nằm trong `report.md`.

## Tái tạo dữ liệu

Nếu cần sinh lại dữ liệu tự tạo, chạy tại thư mục gốc:

```powershell
python gen_data.py
```

Dữ liệu được sinh với seed cố định nên kết quả có thể tái lập.
