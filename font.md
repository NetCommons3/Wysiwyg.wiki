フォント
========

仕様
----

### <a name ="font">フォント

![font](specification/NC2/images/font.png)

指定範囲のフォント（font-family）を指定する。  
HTMLタグの style属性に *font-family* を指定することで実装。  
フォント、フォントサイズの指定によっては fontタグでの実装も。

#### 設定フォント

フォントの指定は webapp/language/{lang名}/lang_common.js の
**fontname** の指定で定義される。

* MS Pゴシック:  
  ＭＳ Ｐゴシック', Osaka, sans-serif;
* MS P明朝:  
  ＭＳ Ｐ明朝', 細明朝, serif;
* MS ゴシック:  
  ＭＳ ゴシック', Osaka-等幅, sans-serif;
* HGP創英角ゴシックUB:  
  HGP創英角ｺﾞｼｯｸUB, sans-serif;
* HGP創英角ポップ体:  
  HGP創英角ﾎﾟｯﾌﾟ体, sans-serif;
* DFP特太ゴシック体:  
  ＤＦＰ特太ゴシック体, sans-serif;
* DFP太丸ゴシック体:  
  ＤＦＰ太丸ゴシック体, sans-serif;
* Arial:  
  arial, helvetica, sans-serif;
* Times New Roman:  
  times new roman', times, serif;
* Courier New:  
  courier new', courier, monospace;


### <a name ="font-size">フォントサイズ

![font](specification/NC2/images/font-size.png)

指定範囲のフォント（font-size）を指定する。  
HTMLタグの style属性に *font-size* を指定することで実装。

#### 設定フォントサイズ

フォントの指定は webapp/language/{lang名}/lang_common.js の
**fontsize** の指定で定義される。

以下数値をそのまま *font-size:* へ指定している。

* 8pt
* 10pt
* 12pt
* 14pt
* 18pt
* 24pt
* 36pt
