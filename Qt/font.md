### pyqt 在 linux 系统，界面显示，文字乱码问题解决

 * 下载 字体
 [[ Download link ] ](https://yunpan.cn/cveaKgi5MHuK7)（提取码：8fbc）
 
 *  在 main.py 添加如下代码
```python
from PyQt4.QtGui import QFontDatabase, QFont
fontId = QFontDatabase.addApplicationFont("./msyh.ttf")
msyh = QFontDatabase.applicationFontFamilies(fontId)[0]
font = QFont(msyh,11)  # 字体大小
app.setFont(font)
```
