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

TinyMCEでは localize機能をもともと実装されている。  
[Localize TinyMCE](https://www.tinymce.com/docs/get-started/localize-your-language/)


機能一覧
--------

### TinyMCE基本機能からの実装

* フォント
* フォントサイズ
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
