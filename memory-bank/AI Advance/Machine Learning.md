# Buổi 1: Tổng quan AI / ML / DL

## 1. Phân biệt AI, ML và DL
- **Artificial Intelligence (AI - Trí tuệ nhân tạo):** Thuật ngữ rộng nhất chỉ các hệ thống hoặc máy móc bắt chước trí thông minh con người để giải quyết vấn đề.
- **Machine Learning (ML - Học máy):** Nhánh con của AI, cho phép máy tính học hỏi từ dữ liệu thay vì được lập trình cứng các quy tắc. 
  - *Ví dụ:* Dữ liệu về giá nhà và diện tích giúp mô hình dự đoán giá căn nhà mới.
- **Deep Learning (DL - Học sâu):** Nhánh con của ML, sử dụng mạng neural nhân tạo (Neural Networks) với nhiều lớp ẩn để xử lý dữ liệu phức tạp (hình ảnh, âm thanh, văn bản).

## 2. Hệ sinh thái Python cho AI/ML
- **Thao tác dữ liệu:** NumPy (tính toán ma trận), Pandas (xử lý bảng dữ liệu).
- **Machine Learning:** Scikit-learn.
- **Deep Learning:** PyTorch, TensorFlow.

## 3. Thực hành nhanh với Google Colab GPU
Google Colab cung cấp môi trường Jupyter Notebook miễn phí trên nền tảng đám mây có hỗ trợ GPU, giúp tăng tốc quá trình huấn luyện mô hình học sâu.

*Ví dụ kiểm tra GPU trong Colab:*
```python
import torch
print("GPU có sẵn không?", torch.cuda.is_available())
```

# Hướng dẫn chi tiết sử dụng Google Colab

## 3.1. Google Colab là gì?
Google Colab (Colaboratory) là dịch vụ chạy Jupyter Notebook trực tuyến miễn phí do Google cung cấp. Nó cho phép bạn viết và thực thi mã Python trực tiếp trên trình duyệt mà không cần cài đặt phần môi trường phức tạp.

## 3.2. Các bước khởi tạo và giao diện cơ bản
1. **Truy cập:** Đến trang [colab.research.google.com](https://colab.research.google.com) và đăng nhập tài khoản Google.
2. **Tạo Notebook mới:** Chọn **File** -> **New notebook**.
3. **Hai loại ô (Cell) chính:**
   - **Code Cell:** Dùng để nhập và thực thi mã Python. Nhấn `Shift + Enter` để chạy ô mã.
   - **Text Cell:** Dùng để soạn thảo nội dung giải thích bằng Markdown.

## 3.3. Cách bật GPU/TPU miễn phí
Khi làm việc với Machine Learning và Deep Learning, chúng ta phải thực hiện hàng triệu phép tính ma trận cùng lúc. CPU thông thường không đủ tối ưu, nên ta cần các phần cứng chuyên dụng:
- **GPU (Graphics Processing Unit - Bộ xử lý đồ họa):** Ban đầu thiết kế cho đồ họa game, nhưng với cấu trúc hàng nghìn nhân (cores) tính toán song song, GPU giúp tăng tốc độ huấn luyện mô hình học máy và học sâu lên rất nhiều lần.
- **TPU (Tensor Processing Unit - Bộ xử lý Tensor):** Là chip mạch tích hợp chuyên dụng do Google phát triển riêng cho việc tính toán mạng neural (tensor operations) trong TensorFlow/PyTorch, mang lại tốc độ cực kỳ cao cho các mô hình lớn.

Để huấn luyện các mô hình Machine Learning hoặc Deep Learning nhanh hơn, bạn nên chuyển sang môi trường GPU:
1. Vào menu **Runtime** ở phía trên cùng.
2. Chọn **Change runtime type**.
3. Tại phần **Hardware accelerator**, chọn **T4 GPU** (hoặc GPU được hỗ trợ).
4. Nhấn **Save**.

## 4. Thao tác với tập tin và dữ liệu
- **Upload file trực tiếp:** Dùng biểu tượng thư mục (Files) ở thanh bên trái để tải dữ liệu lên tạm thời.
- **Kết nối Google Drive:** Kết nối với Google Drive để lưu trữ dữ liệu lâu dài.

*Ví dụ mã kết nối Google Drive:*
```python
from google.colab import drive
drive.mount('/content/drive')
```
# Ví dụ Python cơ bản cho Google Colab

## 1. Biến và phép toán cơ bản
```python
name = "Học AI"
a = 10
b = 5

print(f"Chào mừng đến với {name}!")
print("Tổng:", a + b)
print("Lũy thừa:", a ** 2)
```

## 2. Danh sách (List) và Vòng lặp (Loop)

```python
algorithms = ["Linear Regression", "Decision Tree", "SVM", "Random Forest"]


for index, algo in enumerate(algorithms, 1):
    print(f"{index}. {algo}")
```

## 3. Hàm
```python
def calculate_mean(numbers):
    return sum(numbers) / len(numbers)

scores = [85, 90, 78, 92, 88]
print("Điểm trung bình:", calculate_mean(scores))
```

## 4. Ví dụ về Lệnh rẽ nhánh (If - Elif - Else)

```python
score = 8.5

if score >= 9.0:
    print("Xếp loại: Xuất sắc")
elif score >= 8.0:
    print("Xếp loại: Giỏi")
elif score >= 6.5:
    print("Xếp loại: Khá")
elif score >= 5.0:
    print("Xếp loại: Trung bình")
else:
    print("Xếp loại: Yếu")
```

# Buổi 2: Đại số tuyến tính với NumPy

## 1. Mảng (Array), Vector và Ma trận trong NumPy
Trong Machine Learning, dữ liệu luôn được biểu diễn dưới dạng các mảng đa chiều. NumPy cung cấp kiểu dữ liệu `ndarray` giúp thực hiện tính toán số học nhanh hơn nhiều so với `list` mặc định của Python.

- **Vector (Mảng 1 chiều - 1D):** Biểu diễn một tập hợp các đặc trưng (features) của một đối tượng đơn lẻ.
- **Ma trận (Mảng 2 chiều - 2D):** Biểu diễn tập dữ liệu gồm nhiều dòng (mẫu dữ liệu) và nhiều cột (đặc trưng).

*Ví dụ:*
```python
import numpy as np

# Tạo Vector 1D đại diện cho thuộc tính 1 căn nhà: [Diện tích (m2), Số phòng ngủ, Tuổi nhà]
house_features = np.array([100, 3, 5])
print("Vector đặc trưng nhà:\n", house_features)
print("Kích thước (shape):", house_features.shape)

# Tạo Ma trận 2D gồm 3 căn nhà
dataset = np.array([
    [100, 3, 5],
    [80,  2, 2],
    [150, 4, 10]
])
print("\nMa trận tập dữ liệu:\n", dataset)
print("Kích thước (shape):", dataset.shape)
```

## 2. Các phép toán trên Vector và Ma trận
## 2.1 Phép cộng, trừ và Nhân theo phần tử (Element-wise operations)
Cần hai mảng có cùng kích thước. Các phép toán sẽ diễn ra trên từng cặp phần tử tương ứng.

Ví dụ:
```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print("Phép cộng:", a + b)
print("Nhân từng phần tử:", a * b)
```