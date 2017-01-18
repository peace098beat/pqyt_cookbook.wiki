
# PyQt5インストール Windows

anacondaをインストールすればはじめから入っている。

```
> python -V
Python 3.5.2 :: Anaconda 4.2.0 (64-bit)
```

(2017/01/18現在)
```
> conda list pyqt
pyqt  5.6.0   py35_0
```

終わり。

```python
# -*- coding: utf-8 -*-

import sys
from PyQt5.QtWidgets import QApplication, QWidget, QPushButton

if __name__ == '__main__':
    app = QApplication(sys.argv)
    
    window = QWidget()
    window.show()

    sys.exit(app.exec_())
```