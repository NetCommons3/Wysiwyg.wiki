書式
====

仕様
----

![format](specification/NC2/images/format.png)

それぞれ指定の書式に対してHTMLタグの適用を行う。

### <a name="align">左寄せ / 中央寄せ / 右寄せ

styleの指定を行う。それぞれ

* text-align: left;
* text-align: right;
* text-align: center;


### <a name="itemization">番号付き箇条書き / 箇条書き

* *ol* > *li* タグによる番号づき箇条書き
* *ul* > *li* タグによる箇条書き


### <a name="indent">インデントの増減

* 箇条書きのインデントの増減
* 文章のインデントの増減（margin-left の増減）


### <a name="quote">引用

*&lt;blockquote class="quote"&gt;* タグの適用


### <a name="hr">罫線

*&lt;hr  style="width:100%;height:2px;" /&gt;* の挿入
