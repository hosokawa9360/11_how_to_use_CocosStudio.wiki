#5.Web上での実行とhtml・JavaScriptの出力

Web上での実行は、Android上のように細かな設定がいりませんの、簡単です。

設定が正常に整っていると、適切に編集を行ったプロジェクトを Web上で実行することができます。  
メニューより「 Run on Web 」を選択し「 Run Project 」ボタン（ドロイドのアイコン）をクリックしてください。
  


すると Web 向けにビルドが開始されますので、処理が終わるまでしばらく待ちましょう。  

ビルドが正常に終了すると、ブラウザが立ち上がり実行されます。 


--- 
画面上部にある項目から「 Publish and Package… 」を選択します。  
[screen_shot06](img/screen_shot06.png "Publish and Package ")  

「 Publish and Package 」画面が表示されますので、そこから「 Package 」にある「 Settings 」ボタンをクリックします。
[screen_shot07](img/screen_shot07.png "Settings  ")  

「 Project Settings」画面が表示されますので、左ペインから「 Package 」の項を選択するとパッケージ( APK )生成時の出力パス設定を行うことができます。適切なパスを入力してください。
[screen_shot08](img/screen_shot08.png "Settings  ")  


続いて左ペインから「 Android Setting 」の項を選択すると keystore や Build Options の設定を行うことができます。デバッグだけであれば設定は必要ありませんが、リリースするのであれば keystore や Package Identifier ・ Android Version の設定を行いましょう。ここで keystore を作成することも可能です。

[screen_shot09](img/screen_shot09.png "keystore ・ Build Options 設定 ") 

これで設定が完了しましたので、「 Publish and Package 」画面にて「 OK 」ボタンをクリックしましょう。
[screen_shot10](img/screen_shot10.png "Android APK 出力 ") 

パッケージのビルドが開始されますので、ビルドが終わるまで少し待ってください。正常に終了すると、「 Project Settings」画面で設定したパスに、 APK ファイルが出力されています。
[screen_shot11](img/screen_shot10.png "Android APK のビルド") 



