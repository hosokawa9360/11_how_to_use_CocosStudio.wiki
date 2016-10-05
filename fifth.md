#5.Web上での実行とhtml・JavaScriptの出力

Web上での実行は、Android上のように細かな設定がいりませんの、簡単です。

## ﾌﾟﾛｼﾞｪｸﾄのプレビュー
メニューバーから[Preview]ボタンをクリックすると実装状況をプレビュー画面で確認することができます。  
シミュレータ上でﾌﾟﾛｼﾞｪｸﾄの内容を瞬時にプレビューできるため、開発時のこまめな確認はプレビュー画面を利用することをお勧めします。
![screen_shot12](img/screen_shot12.png "プレビューボタン")   

## ﾌﾟﾛｼﾞｪｸﾄの実行
設定が正常に整っていると、適切に編集を行ったプロジェクトを Web上で実行することができます。  
![Run Project]メニューより「 Run on browser 」を選択してください
（ダイアログが表示された学生は「 Run on default browser 」ボタンをクリックする）

![screen_shot13](img/screen_shot13.png "Run Project")   
![screen_shot14](img/screen_shot14.png "Run in browser")   

すると Web 向けにビルドが開始されます。
ビルドが正常に終了すると、ブラウザが立ち上がり実行されます。
具体的にはpython言語で作られたWebサーバが起動し、ビルドされたデータがロードされます。
![screen_shot19](img/screen_shot19.png "Webサーバが起動し")  
この処理は時間がかかりますので、終わるまでしばらく待ちましょう。  
![screen_shot20](img/screen_shot20.png "Run in browser")  

 -- 表示が途中で止まってしまう原因と解決  
１．127.0.0.1へのアクセスが禁止されている。  
解決方法１）信頼済みサイトとして登録する  
![screen_shot15](img/screen_shot15.png "chromeの設定　ネットワーク")  
![screen_shot16](img/screen_shot16.png "信頼済みサイト")  
![screen_shot17](img/screen_shot17.png "信頼済みサイトに127.0.0.1を登録") 

解決方法２）ブラウザのキャッシュを削除する
chromeの場合：停止しているブラウザ表示上でF12キーを押して、developerToolを起動する。  
ツールバーの「更新」アイコンを右クリックし、キャッシュの消去とハードウェアの再読み込みを選択する。  
![screen_shot18](img/screen_shot18.png "キャッシュの消去") 

 ---
画面上部にある項目から「 Publish and Package… 」を選択します。  
![screen_shot06](img/screen_shot06.png "Publish and Package ")  

「 Publish and Package 」画面が表示されますので、そこから「 Package 」にある「 Settings 」ボタンをクリックします。
![screen_shot07](img/screen_shot07.png "Settings  ")  

「 Project Settings」画面が表示されますので、左ペインから「 Package 」の項を選択するとパッケージ( APK )生成時の出力パス設定を行うことができます。適切なパスを入力してください。
[screen_shot08](img/screen_shot08.png "Settings  ")  


続いて左ペインから「 Android Setting 」の項を選択すると keystore や Build Options の設定を行うことができます。デバッグだけであれば設定は必要ありませんが、リリースするのであれば keystore や Package Identifier ・ Android Version の設定を行いましょう。ここで keystore を作成することも可能です。

![screen_shot09](img/screen_shot09.png "keystore ・ Build Options 設定 ")

これで設定が完了しましたので、「 Publish and Package 」画面にて「 OK 」ボタンをクリックしましょう。
![screen_shot10](img/screen_shot10.png "Android APK 出力 ")

パッケージのビルドが開始されますので、ビルドが終わるまで少し待ってください。正常に終了すると、「 Project Settings」画面で設定したパスに、 APK ファイルが出力されています。
![screen_shot11](img/screen_shot10.png "Android APK のビルド")
