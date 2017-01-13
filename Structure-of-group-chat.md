# チャット
## WebRTC
ブラウザ間でVoice/Textチャットを行う仕組みを利用
このため、使えるブラウザは、Chromeのみになります。


## GroupChatの作成
詳しくは各種WebAPIを参考のこと
http://nttcom.github.io/skyway/alpha-release.html
https://tokbox.com/developer/sdks/js/reference/OT.html#initSession

### 実装方法
SessionIDによって部屋を分けるため、任意のユーザーに対して共通のSessionIDを付与すればチャットを実現する事が可能。