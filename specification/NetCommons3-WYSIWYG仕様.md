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

* WYSIWYG呼び出しは NetCommonsプラグイン中の NetCommonsFormHelper::wysiwyg() メソッドによる
* 現在、NetCommonsプラグイン中の webroot/js/wysiwyg.js を読み込んでいるようだが、この読み込みは WYSIWYGプラグインで受け持つ(または、wysiwyg.js の配置は)
* NetCommonsプラグインでは wysiwyg() メソッド呼び出しのみが残る


    WYSIWYG側で element を用意して scriptを読み込ませる。
    NetCommonsFormHelperはそれを呼び出すことで wysisyg実装を行う。
        --> NetCommonsFormHelperの修正は pull request で OK。


### 確認点

* [x] tinymce の読み込みは NetCommons3 本体で行うのか、Wysiwygプラグインで行うのか  
  ➜ NetCcommons3本体でOK。tex利用予定の mathjax はどうするか要検討。



機能一覧
--------

### TinyMCE基本機能からの実装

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


### TinyMCE機能の拡張が必要な機能

一部の実装については TinyMCE の機能が利用できたり、流用出来たりしそうな機能。  

* 動画
* 画像  
  画像アップロードを NC3プラグインと連携
* 絵文字・顔文字・アイコン  
  TinyMCEの機能と結合など可能か
* カラーピッカー  
  NC2ベースのものと、TinyMCEのものの比較検討。ACさん実装のカラーピッカー。


### 独自TinyMCE用プラグイン開発

* TeX
* 書籍検索
