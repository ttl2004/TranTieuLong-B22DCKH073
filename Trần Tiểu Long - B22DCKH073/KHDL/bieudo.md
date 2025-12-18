## Thư viện cần import chính
``` python
import matplotlib.pyplot as plt
import numpy as np
```
## Vẽ biểu đồ
- Dùng hàm **plot()**: ***(Dùng vẽ biểu đồ line graph, cũng có thể vẽ biểu đồ scatter plot)***
    + Hàm này vẽ các điểm trong biểu đồ
    + Mặc định sẽ nối các điểm bằng đường thẳng
    + Tham số truyền vào cơ bản là:
        + Mảng chứa tọa độ thuộc trục X
        + Mảng chứa tọa độ thuộc trục y
    + Ví dụ:
    ![alt text](image.png)

    + Một số tham số truyền vào plot() khác:
        + Tham số "**marker**" --> Kiểu dạng điểm dữ liệu

            | Marker | Ký hiệu | Ý nghĩa        |   |          |
            | ------ | ------- | -------------- | - | -------- |
            | `'.'`  | ●       | Điểm nhỏ       |   |          |
            | `','`  | ,       | Pixel          |   |          |
            | `'o'`  | ○       | Hình tròn      |   |          |
            | `'v'`  | ▽       | Tam giác xuống |   |          |
            | `'^'`  | △       | Tam giác lên   |   |          |
            | `'<'`  | ◁       | Tam giác trái  |   |          |
            | `'>'`  | ▷       | Tam giác phải  |   |          |
            | `'s'`  | □       | Hình vuông     |   |          |
            | `'p'`  | ⬟       | Ngũ giác       |   |          |
            | `'*'`  | ★       | Ngôi sao       |   |          |
            | `'h'`  | ⬢       | Lục giác       |   |          |
            | `'+'`  | +       | Dấu cộng       |   |          |
            | `'x'`  | ×       | Dấu nhân       |   |          |
            | `'D'`  | ◆       | Kim cương      |   |          |
            | `'     | '`      |                |   | Gạch dọc |
            | `'_'`  | —       | Gạch ngang     |   |          |

            + Ví dụ:
            ![alt text](image-1.png)

        + Tham số "**ms**" --> Tăng kích thước điểm --> đi kèm với tham số "**marker**"
        ![alt text](image-2.png)

        + Tham số "**fmt**" --> Dạng marker|line|color --> Truyền đúng thứ tự
            + *marker*: Kiểu dạng điểm (như trên)
            + *line*": Kiểu đường kẻ

                | Linestyle          | Ký hiệu  | Mô tả          |
                | ------------------ | -------- | -------------- |
                | `'-'`              | solid    | Đường liền     |
                | `'--'`             | dashed   | Đường nét đứt  |
                | `'-.'`             | dash-dot | Gạch chấm      |
                | `':'`              | dotted   | Đường chấm     |
                | `'None'` hoặc `''` |          | Không vẽ đường |

                ```python
                plt.plot(x, y, linestyle='--')
                # viết ngắn hơn
                plt.plot(x, y, '--')
                ```
            
            + *color*: Kiểu màu
                | Ký hiệu | Màu     |
                | ------- | ------- |
                | `'b'`   | Blue    |
                | `'g'`   | Green   |
                | `'r'`   | Red     |
                | `'c'`   | Cyan    |
                | `'m'`   | Magenta |
                | `'y'`   | Yellow  |
                | `'k'`   | Black   |
                | `'w'`   | White   |

                ```python
                plt.plot(x, y, color='r')
                # hoặc có thể viết thẳng tên (có hỗ trợ tên màu CSS, RGB)
                plt.plot(x, y, color='blue')
                plt.plot(x, y, color='orange')
                plt.plot(x, y, color='purple')
                ```
            + Ví dụ:
            ![alt text](image-3.png)

+ Đặt tên trục và biểu đồ
    + **xlabel**: Tên trục X 
    + **ylabel**: Tên trục Y
    + **title**: Tên biểu đồ
    ![alt text](image-4.png)

+ **Vẽ nhiều đồ thị trong 1 hình:**
    + **subplot()**: 
        + Dùng để vẽ nhiều đồ thị trong 1 hình
        + Nhận 3 tham số lần lượt là *hàng, cột, vị trí*

        ```python
        plt.subplot(2,2,1) 
        # 2 là số hàng, 2 là số cột, 1 là vị trí biểu đồ sẽ hiển thị
        +---+---+
        | 1 | 2 |
        +---+---+
        | 3 | 4 |
        +---+---+
        ```
    + **suptitle()**: Đặt tên cho hình (hình đã chia bởi subplot)

        ![alt text](image-5.png)

+ **Vẽ nhiều biểu đồ đè lên nhau:**
    ![alt text](image-6.png)

    + **Đặt tên cho từng biểu đồ (từng đường,..):**
        + Dùng hàm **legend()**:
            + Đi kèm với tham số label của hàm plot()
            ![alt text](image-7.png)


+ **Vẽ biểu đồ scatter plot**:
    + Dùng hàm **scatter()**:
        + Biểu diễn các điểm
        ![alt text](image-8.png)

        + Các tham số đi kèm:
        ![alt text](image-9.png)

+ **Vẽ biểu đồ histogram:**
    + Dùng hàm **hist()**:
        ![alt text](image-10.png)

        + Các tham số:
            ![alt text](image-11.png)

## Giải bài tập trong đề cương ôn tập

#### Bài 1
```
Bài tập 1: Cho dữ liệu về dân số và thời gian như sau:
years = [2010, 2012, 2014, 2016, 2018, 2020, 2022] 
population = [1.2, 1.35, 1.5, 1.65, 1.8, 1.95, 2.1]
Yêu cầu:
-	Vẽ đồ thị đường biểu diễn dân số theo thời gian. 
-	Gắn nhãn trục X là “Năm” và trục Y là “Dân số (triệu người)”. 
-	Thêm tiêu đề “Tăng trưởng dân số qua các năm”. 
-	Đánh dấu các điểm dữ liệu bằng chấm tròn và nối bằng đường liền.

```
```python
import matplotlib.pyplot as plt
import numpy as np

x = np.array([2010, 2012, 2014, 2016, 2018, 2020, 2022])
y = np.array( [1.2, 1.35, 1.5, 1.65, 1.8, 1.95, 2.1])

plt.title("Tăng trưởng dân số qua các năm")
plt.xlabel("Năm")
plt.ylabel("Dân số (triệu người)")

plt.plot(x, y, "o-")
plt.show()
```
![alt text](image-12.png)

#### Bài 2
```
Bài tập 2: Cho dữ liệu về chiều cao và cân nặng của 10 người như sau:
height = [150, 155, 160, 165, 170, 172, 175, 178, 180, 185]  
weight = [45, 48, 52, 56, 60, 63, 65, 70, 72, 78]  
Yêu cầu:
-	Vẽ scatter plot với chiều cao trên trục X và cân nặng trên trục Y. 
-	Dùng màu sắc khác nhau (ví dụ: đỏ) và kích thước điểm là 60. 
-	Thêm tiêu đề “Mối quan hệ giữa chiều cao và cân nặng”. 
-	Hiển thị lưới (grid) của đồ thị.

```

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.array([150, 155, 160, 165, 170, 172, 175, 178, 180, 185])
y = np.array([45, 48, 52, 56, 60, 63, 65, 70, 72, 78])

colors = np.array(["red", "blue", "yellow", "pink", "black", "green", "gray", "purple", "orange", "cyan"])

plt.title("Mối quan hệ giữa chiều cao và cân nặng")
plt.xlabel("Chiều cao")
plt.ylabel("Cân nặng")

plt.scatter(x, y, s = 60, c = colors)
plt.grid(True)

# Hiển thị
plt.show() # Bắt buộc có để hiển thị biểu đồ
```
![alt text](image-13.png)

#### Bài 3
```
Bài tập 3: Tạo dữ liệu điểm thi ngẫu nhiên của 50 sinh viên với giá trị điểm thi từ 40 đến 100 (sử dụng random). 
Yêu cầu:
-	Vẽ biểu đồ histogram của điểm thi với số bin = 6. 
-	Gắn nhãn trục X là “Điểm số” và trục Y là “Số lượng sinh viên”. 
-	Thêm tiêu đề “Phân bố điểm thi cuối kỳ”. 
-	Tô màu cột histogram và thêm đường viền đen cho cột.

```
```python 
import matplotlib.pyplot as plt
import numpy as np

x = np.random.randint(40, 100, size = 50)

plt.title("Phân bố điểm thi cuối kỳ")
plt.xlabel("Điểm số")
plt.ylabel("Số lượng sinh viên")

plt.hist(x, bins = 6, color="green", edgecolor = "black")
plt.show()
```
![alt text](image-14.png)