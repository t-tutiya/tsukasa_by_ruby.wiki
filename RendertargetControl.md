.RenderTargetControlコントロール
#解説

* 描画コントロールをグループ化するためのコントロールです。LayoutControlと異なり、単独でも透明なImageコントロールとして機能します。
* 内部的には````DXRuby::RenderTarget````クラスを生成し配下の子コントロールをそのオブジェクト上に描画します。
* RenderTargetControlに透過や回転などを設定した場合、配下の子コントロールにも適用されます。
* Drawableモジュールを継承しており、Drawableモジュールの全てのコマンドを使用できます。
* Clikableモジュールをインクルードしており、Clikableの全てのコマンドを使用できます。

#プロパティ

無し
