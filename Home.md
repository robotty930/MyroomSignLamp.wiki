# MyroomSignLampの基本情報
MyroomSignLampは[ESP-WROOM-02](http://akizukidenshi.com/catalog/g/gK-12236/)でLEDを制御しています。開発環境は「Arduino IDE」です。[ソースコードはこちら](https://github.com/robotty930/MyroomSignLamp/blob/master/ESP8266wifiLedKeijiban/ESP8266wifiLedKeijiban.ino)に掲示しました。また、本ソースコードの作成にはこれらのサイトを参考にさせていただきました。  
[ESP8266 Web Server with Arduino IDE](https://randomnerdtutorials.com/esp8266-web-server-with-arduino-ide/)  
[Webブラウザから操作する](https://www.hiramine.com/physicalcomputing/espwroom02/webservercontrol.html)  
ブラウザから操作するので、同じSSIDのWifiに接続していればパソコンからもスマホからMyroomSignLampにアクセスすることが可能です。[実際に使っているときの様子を動画にまとめました。](https://youtu.be/1Ar7sUHQX8o)  
wifiに接続されているかは裏の青いLEDの点灯を見れば確認できるようになっています。
![200628_184024_00009908](https://user-images.githubusercontent.com/67456219/85944254-59114080-b970-11ea-9ce8-4d3a9fe4d585.png)
# MyroomSignLampを作った経緯
## ビデオ通話中の時に部屋に入ってきてほしくなかったから
うちでは私の親は特にノックや確認をあんまりせずに部屋に入ったり話かけたりします(たまに確認することもありますが)。普段でしたらそれは特に困ることもなかったので、その状態が続いていました。しかし、最近は授業などでビデオ通話をする機会が増えました。その時に、いつも通りに話しかけながら部屋に入られたりすると、ビデオ通話を一時的にとはいえ中断したり、集中できなかったりするので少し困ります。ただ、親も意地悪でそういうことをしてくるのではなく、入るまで状況がわからないので仕方がないことでもありました。ですのでその問題を解決するために、通話で使うパソコンやスマホから操作できるサインランプ(「ON AIR」や「使用中」など光る看板みたいなもの)を作ることにしました。
## Wifiを使用した工作をしてみたかったから
ブラウザから操作できるようにしたのは「ビデオ通話で使う機器から操作できるから」以外の理由もあります。大学で組込みを学んでいくとIoTの話をよく耳にするようになりました。IoTの話題自体は前々から雑誌やWebニュースなどで聞くことはありましたが、授業で耳にすることはあまりありませんでした。これをきっかけにIoTデバイスの開発を意識してWifiを使った工作をしてみたいと考えるようになったこともあって、ブラウザ経由で操作可能なサインランプを作ることにしました。