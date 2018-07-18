## 处理文件、摄像头和图形用户界面

### 基本IO操作

#### 读写图像文件

- imread()和imwrite()能支持各种静态文件格式 *在[python code](https://github.com/songruoningbupt/thyroid_nodule/blob/master/code/src/preprocess/read_xml.py)中有尝试*
- 在Python和Numpy中表示一副图像的细节 *无论哪个格式，每个像素都会有一个值，但是不同格式表示像素的方式有所不同*
    - 通过二维NumPy数组来简单的创建一个黑色的正方形图像，每一个像素都由一个8位整数来表示
        ```
            def numpy_image():
                img = numpy.zeros((3, 3), dtype=numpy.uint8)
                print(img)
                # [[0 0 0]
                #  [0 0 0]
                # [0 0 0]]
        ```
    - 通过cv2.cvtColor来添加上颜色
        ```
            img = cv2.cvtColor(img, cv2.COLOR_GRAY2BGR)
            print(img)
            # [[[0 0 0]
            #  [0 0 0]
            # [0 0 0]]
            # [[0 0 0]
            # [0 0 0]
            # [0 0 0]]
            # [[0 0 0]
            # [0 0 0]
            # [0 0 0]]]
        ```
    - 每个像素都是有3元数组表示，即为BGR通道，同理的还有HSV
