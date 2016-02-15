NetCommons3 WYSIWYG仕様
=======================

概要
----

* [NetCommons2のWYSIWYG](NetCommons2 WYSIWYG仕様) と同様の実装を行う。
* TinyMCE ベースの WYSIWYGとして実装する。
* zip圧縮機能は除外する。
* 書籍検索機能については amazonではなく GoogleBooks検索とする。
* 顔文字／アイコン、画像アップロード、ファイル添付については既存プラグインと連携を行う。


### 言語について

Issue: [#1 言語について](https://github.com/NetCommons3/Wysiwyg/issues/1)

TinyMCEでは localize機能をもともと実装されている。  
[Localize TinyMCE](https://www.tinymce.com/docs/get-started/localize-your-language/)

* 英語
* 日本語

の環境を用意する。
(CakePHPの Config.lang(?)の設定値を読みこんで言語の切替を行えるようにする。)


### NC3実装方法

Issue: [#2 WYSIWYGの呼び出しの実装](https://github.com/NetCommons3/Wysiwyg/issues/2)


### 確認点

* [x] tinymce の読み込みは NetCommons3 本体で行うのか、Wysiwygプラグインで行うのか  
  ➜ NetCcommons3本体でOK。tex利用予定の mathjax はどうするか要検討。



機能一覧
--------

### TinyMCE基本機能からの実装

Issue: [#3 TinyMCE基本機能部分の実装](https://github.com/NetCommons3/Wysiwyg/issues/3)

* フォント・フォントサイズ
* 見出し・段落
* 文字装飾
* 書式
* 書式の削除
* 元に戻す・やり直し
* 表(table)
* URL
* HTMLソース表示
* プレビュー

### TinyMCE外観の変更

Issue: [#4 TinyMCEの外観を NC3標準に合わせる対応](https://github.com/NetCommons3/Wysiwyg/issues/4)


### TinyMCE機能の拡張が必要な機能

一部の実装については TinyMCE の機能が利用できたり、流用出来たりしそうな機能。  

* Issue: [#5 動画(YouTube)を挿入する](https://github.com/NetCommons3/Wysiwyg/issues/5)
* Issue: [#6 画像を挿入する](https://github.com/NetCommons3/Wysiwyg/issues/6)  
  画像アップロードを NC3プラグインと連携
* Issue: [#7 絵文字・顔文字・アイコンを挿入する](https://github.com/NetCommons3/Wysiwyg/issues/7)  
  TinyMCEの機能と結合など可能か
* Issue: [#8 カラーピッカー機能をNC3のカラーピッカーに変更する](https://github.com/NetCommons3/Wysiwyg/issues/8)  
  NC2ベースのものと、TinyMCEのものの比較検討。ACさん実装のカラーピッカー。
* Issue: [#11 添付ファイル（ファイルへのリンク）を挿入する](https://github.com/NetCommons3/Wysiwyg/issues/11)

### 独自TinyMCE用プラグイン開発

* Issue: [#9 Tex（数式）を挿入する](https://github.com/NetCommons3/Wysiwyg/issues/9)
* Issue: [#10 書籍検索から書籍へのリンクを挿入する](https://github.com/NetCommons3/Wysiwyg/issues/10)
