
# 参考
http://r9y9.github.io/blog/2013/10/27/qt-mediaplayer-demo/

```python
import os
import sys

from PyQt5.QtGui import *
from PyQt5.QtCore import *
from PyQt5.QtWidgets import *
from PyQt5.QtMultimedia import *
from PyQt5.QtMultimediaWidgets import *

Signal = pyqtSignal
Slot = pyqtSlot


class PhononVideoPlayer(QWidget):
    def __init__(self, url=None, parent=None):
        QWidget.__init__(self)
        self.setWindowTitle('Video Player')



        # Phonon Objects
        # ***************
        self.mediaPlayer = QMediaPlayer(None, QMediaPlayer.VideoSurface)
        self.videoWidget = QVideoWidget()
        self.videoWidget.setMinimumHeight(128)

        self.mediaPlayer.setVideoOutput(self.videoWidget)

        # Timer
        # *****
        self.timer = QTimer()
        self.timer.setInterval(1000/30)
        self.timer.timeout.connect(self.tock)
        self.timer.start()
        # self.mediaPlayer.setTickInterval(1 / 30 * 1000)  # [ms]
        # self.mediaPlayer.tick.connect(self.tock)
        # self.time = 0

        # UI 生成
        # ***************
        self.setupUI()


        # 再生ファイル
        self.url = url
        if url is not None:
            self.set_url(self.url)

    def setupUI(self):

        """UI生成シーケンス.
        可視性を高めるため別に記述
        """

        # Ctrl UI
        self.btn_start = QPushButton('PLAY', self)
        self.volume_slider = QSlider(Qt.Horizontal,self)
        self.volume_slider.setRange(0, 100)
        self.volume_slider.setSingleStep(1)

        self.mediaPlayer.positionChanged.connect(self.volume_slider.setValue)
        self.mediaPlayer.durationChanged.connect(self.volume_slider.setMaximum)

        self.volume_slider.valueChanged.connect(self.mediaPlayer.setPosition)

        # self.volume_slider.setAudioOutput(self.audio)
        # self.seek_slider = Phonon.SeekSlider(self.media, self)
        # self.seek_slider.setSingleStep(1 / 30 * 1000)  # [ms]

        # Status Label
        self.status_label = QLabel(self)
        self.status_label.setAlignment(Qt.AlignRight | Qt.AlignCenter)

        # Layout
        layout = QGridLayout(self)
        # 一段目
        layout.addWidget(self.videoWidget, 0, 0, 1, 3)
        # 二段目
        layout.addWidget(self.btn_start, 1, 0)
        layout.addWidget(self.volume_slider, 1, 1)
        layout.addWidget(self.status_label, 1, 2)
        # layout.setRowStretch(1, 1)
        # 三段目
        # layout.addWidget(self.seek_slider, 2, 0, 1, 3)

        # Signal
        self.mediaPlayer.stateChanged.connect(self._handle_StateChanged)
        # self.mediaPlayer.finished.connect(self.restart)
        self.btn_start.clicked.connect(self._handle_BtnStart)



    def _handle_StateChanged(self, newstate):

        """MediaPlayerの状態遷移時のコールバック
        ボタンの文字を変更している．
        """

        if newstate == QMediaPlayer.PlayingState:
            self.btn_start.setText('PAUSE')
        elif (newstate != QMediaPlayer.PausedState or newstate != QMediaPlayer.StoppedState):
            self.btn_start.setText('PLAY')


    def _handle_BtnStart(self):

        """再生/停止を行うボタンのコールバック"""

        if self.mediaPlayer.state() == QMediaPlayer.PlayingState:
            # self.media.stop()
            self.mediaPlayer.pause()
        else:
            self.mediaPlayer.play()

    def set_url(self, url):

        """外部から再生ファイルをセット.
        ファイルがセットされると状態遷移しStateChangedがコールされる"""

        assert os.path.exists(url)
        url = QUrl.fromLocalFile(url)
        self.url = url
        contents = QMediaContent(url)
        self.mediaPlayer.setMedia(contents)


    @Slot()
    def tock(self):
        """一定時間ごとに呼び出される"""
        self.time = self.mediaPlayer.position()
        print(self.time)
        time = self.time
        time = time / 1000.
        h = int(time / 3600.)
        m = int((time - 3600 * h) / 60.)
        s = int(time - 3600 * h - m * 60)
        self.status_label.setText('%02d:%02d:%02d' % (h, m, s))

    @Slot()
    def restart(self):
        self.mediaPlayer.setPosition(0)


def main():
    VIDEO_PATH = "../data/EXP001_09.avi"
    app = QApplication(sys.argv)
    window = PhononVideoPlayer(url=VIDEO_PATH)
    window.show()
    # It's exec_ because exec is a reserved word in Python
    sys.exit(app.exec_())


if __name__ == "__main__":
    main()



```