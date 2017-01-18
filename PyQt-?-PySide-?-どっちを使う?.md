

# PyQt ? PySide ? どっちを使う?
現在2017/1/18

結論=PyQt

## 経緯
一年ほど前からPySideを使ってアプリを使っている．

PySideの最新は1.2.1でPython=3.3しか使えない．
PySideを中心にGUI開発をしていると，古いPythonしか使えず，周辺モジュールとの関係で不都合が生じる．

```
> conda search pyside
pyside
                             1.1.2                    py27_0  defaults
                             1.1.2                    py33_0  defaults
                             1.2.0                    py27_0  defaults
                             1.2.0                    py33_0  defaults
                             1.2.1                    py27_0  defaults
                          *  1.2.1                    py33_0  defaults
```

1. 例えば PyQtGraph

python34からしか使えない．むしろpython3.5に対応している．

```
> conda search pyqtgraph
pyqtgraph                    0.9.10                   py27_0  defaults
                             0.9.10                   py34_0  defaults
                             0.9.10                   py35_0  defaults
                             0.9.10                   py27_1  defaults
                             0.9.10                   py34_1  defaults
                             0.9.10                   py35_1  defaults
```

なのでPySide => PyQt5に移行します．