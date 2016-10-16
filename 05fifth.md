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

「 Publish and Package 」画面が表示されますので、そこから「 Publish 」にある「 ** Publish Resource ** 」ボタンをクリックします。 

![screen_shot21](img/screen_shot21.png "Settings  ")  

この作業で、Cocos Studio で作成した画面を構成するプログラムが自動的に作成されます。  
ﾌﾟﾛｼﾞｪｸﾄのPackage(パッケージ)作業が始まり、それが終わるとCocos StudioのOutウィンドウに「Project published」と表示されます。  
![screen_shot22](img/screen_shot22.png "Project published ")  

##　パブリッシュで出来上がったファイルを確認する

Cocos StudioのResourceペインに表示されているﾌﾟﾛｼﾞｪｸﾄ名の上で右クリックしてメニューを表示し、その中で「Open Containing Folder」を選択します。  

![screen_shot23](img/screen_shot23.png "Open Containing Folder ")  

自動的にエクスプローラが起動してﾌﾟﾛｼﾞｪｸﾄに必要なファイルが入ったフォルダが表示されます。  このフォルダを気楽と、ﾌﾟﾛｼﾞｪｸﾄに必要なファイルを確認できます。  

## このフォルダから実行するには、

コマンドラインを起動して（WindowsキーとR押してcmd入力Enter)、このフォルダに移動します。

移動したら、　`cocos run -p web`　を入力してEnterキーを押します。
コマンドプロンプト内でコンパイルが始まり、プログラムが実行されるのがわかるでしょう。
※ここでコンパイルされて実行されているのは、今みなさんがコーディングしているプログラムではなく、Cocos2d-xで用意されたPythonで書かれたWebサーバのプログラムです。  
起動されたWebサーバのプログラムでブラウザのリクエストを受け取り、Cocos2d-xのJavaScriptで書かれれページを読み込んでブラウザで表示します。

