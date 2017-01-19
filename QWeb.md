
# プロキシを通す
```python
    @Slot(str)
    def set_proxy(self, ip='160.196.170.48'):
        proxy = QtNetwork.QNetworkProxy()
        proxy.setType(QtNetwork.QNetworkProxy.HttpProxy)
        proxy.setHostName(ip)
        proxy.setPort(8080)
        QtNetwork.QNetworkProxy.setApplicationProxy(proxy)
```
