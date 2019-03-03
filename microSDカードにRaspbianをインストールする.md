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
### Windowsのフォーマットは使用しない
SDカードの認識時に下記の通知が表示されるが、すべてキャンセルを選択する  
![windows_format](https://github.com/rpi-mokumoku-org/hands-on/blob/images/sdcard/windows_format.jpg?raw=true "windows_format")  



### SDCardFormatterをインストール
下記サイトからインストーラをダウンロードし、インストールする
https://www.sdcard.org/downloads/formatter_4/  

### SDCardFormatterをつかってSDカードをフォーマット
![formatter](https://github.com/rpi-mokumoku-org/hands-on/blob/images/sdcard/formatter.png.jpg?raw=true "formatter")  
microSDカードが認識されているドライブを選択してフォーマットする

## RaspbianのイメージをmicroSDカードへ書き込み
### Etcherをインストール
https://www.balena.io/etcher/

### Etcherを起動し、イメージを書き込み
![Etcher_select_image](https://github.com/rpi-mokumoku-org/hands-on/blob/images/sdcard/Etcher_select_image.jpg?raw=true "Etcher_select_image")  
ダウンロードしておいたRaspbianのイメージファイルを選択

![Etcher_flash](https://github.com/rpi-mokumoku-org/hands-on/blob/images/sdcard/Etcher_flash.jpg?raw=true "Etcher_flash")  
書き込みを実施


## ラズパイを起動

### 接続を確認
- microSDカードが挿入済み
- 無線マウス・キーボード（受信端子）がUSBソケットに接続済み
- ディスプレイがHDMIソケットに接続済

### ACアダプターを電源に接続
ラズパイに通電されることでOSの起動が始まる（電源スイッチは無い）

## 起動
GUIの起動が終わると、セットアップツールが勝手に起動するので設定していく  
![](https://github.com/rpi-mokumoku-org/hands-on/blob/images/sdcard/rpi1.png?raw=true)  
![](https://github.com/rpi-mokumoku-org/hands-on/blob/images/sdcard/rpi2.png?raw=true)  
Countryを選択すれば、言語、タイムゾーンは自動選択される  
![](https://github.com/rpi-mokumoku-org/hands-on/blob/images/sdcard/rpi3.png?raw=true)  
OSのデフォルトユーザーとなるpiユーザーのパスワードを決める。毎OSログイン時に使用するので忘れないものを  
![](https://github.com/rpi-mokumoku-org/hands-on/blob/images/sdcard/rpi4.png?raw=true)  
Wifiの設定  
![](https://github.com/rpi-mokumoku-org/hands-on/blob/images/sdcard/rpi5.png?raw=true)  
各種パッケージソフトウェアのインストールが求められるが、時間がかかるのでSkipを選択する  
![](https://github.com/rpi-mokumoku-org/hands-on/blob/images/sdcard/rpi6.png?raw=true)  
再起動を求められるのでRebootを選択  

## さいごに
これを読むより公式のドキュメントを読むほうが安心安全。  
https://www.raspberrypi.org/documentation/  
SDカードのフォーマットツールも、OSイメージの書込みツールも公式のドキュメントに推奨が書かれている。  
この手順は2019/3/1時点の公式の推奨手順に準拠。