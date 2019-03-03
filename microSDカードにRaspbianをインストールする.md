## 2通りのインストール方法
Raspbianのインストールには2通りの方法がある。  
- NOOBSのインストーラを使用する方法
- RaspbianのOSイメージを書き込む方法  

公式では、初心者向けとして前者の方法が勧められているが、前者の方法だと1時間ほど時間が掛かるので、ここでは後者の方法を紹介。


## RaspbianのOSイメージをダウンロード
https://www.raspberrypi.org/downloads/

![Raspbian](https://github.com/rpi-mokumoku-org/hands-on/blob/images/sdcard/raspbian1.jpg?raw=true "Raspbian")
**Raspbian** を選択

![image](https://github.com/rpi-mokumoku-org/hands-on/blob/images/sdcard/raspbian2.jpg?raw=true "image")
**Raspbian Stretch with desktop and recommended software** の **Download ZIP** からファイルをダウンロード  
ファイルサイズが大きいのと、恐らくファイルサーバー側の回線が貧弱なため完了までに1時間ほど掛かる。  


## microSDカードをフォーマットする
### SDCardFormatterをインストール
下記サイトからインストーラをダウンロードし、インストールする
https://www.sdcard.org/downloads/formatter_4/  

### SDCardFormatterをつかってSDカードをフォーマット
画像
microSDカードが認識されているドライブを選択してフォーマットする

## ラズパイを起動

### 接続を確認
- microSDカードが挿入済み
- 無線マウス・キーボード（受信端子）がUSBソケットに接続済み
- ディスプレイがHDMIソケットに接続済

### ACアダプターを電源に接続

## 起動
国言語タイムゾーン
Piユーザーのパスワード
Wifi
パッケージのアップデート（sudo api-get upgrade update）
Reboot




## さいごに
これを読むより公式のドキュメントを読むほうが安心安全。  
https://www.raspberrypi.org/documentation/  
SDカードのフォーマットツールも、OSイメージの書込みツールも公式のドキュメントに推奨が書かれている。  
この手順は2019/3/1時点の公式の推奨手順に準拠。