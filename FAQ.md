# 艦これウィジェットをアップデートしたいんですけど

Chromeの拡張機能は、[GoogleChromeのポリシー](https://developer.chrome.com/extensions/autoupdate)にのっとってChrome再起動時に[自動でアップデート](https://support.google.com/chrome_webstore/answer/1054246?hl=ja)されるようになっています。しかし、今すぐ手動でアップデートしたい場合は、以下の手順に従ってやってみてください。

1. Chromeブラウザでアドレス欄に`chrome://extensions`と入力してアクセスする
2. 右上の`デベロッパー モード`のチェックボックスにチェックを入れる
3. すぐ下に現れる`拡張機能を今すぐ更新`をクリックする


参考
- [Chrome拡張機能をマニュアル操作でアップデートする方法 : ライフハッカー［日本版］ ](http://www.lifehacker.jp/2011/06/110530chromeupdate.html)

# スクショのショートカットってどうやんの

`Ctrl` + `Shift` + `0`（テンキーじゃないほう）で撮れます。

スクショのショートカットは、APPモードでは[0.6.0.2](https://github.com/otiai10/kanColleWidget/releases/tag/v0.6.0.2)、WHITEモードでは[1.3.8.1](https://github.com/otiai10/kanColleWidget/releases/tag/v1.3.8.1)から利用できるようになっています。

しかし、再インストール・再起動でも全く反応が無い場合は、以下のことを試してみてください。

1. Chrome拡張機能管理画面`chrome://extensions/`へ行く
2. 一番下にある[キーボードショートカット](https://pbs.twimg.com/media/Bqs2GFtCYAE1sVz.png)を押す
3. ごにょごにょする

# プレー画面の最前面固定をしたいんですけど

参照: https://github.com/otiai10/kanColleWidget/issues/581

# 入渠リマインダーが登録されてない

入渠のリマインダーは「リッチな設定」を変更しないと有効になりません。任務管理や着手忘れ防止アラートその他の便利機能についても、設定から変えてはじめて有効になります。

# 艦これウィジェットがクラッシュしました
現在タックル中 : https://github.com/otiai10/kanColleWidget/issues/270

# Chromeがクラッシュする
現在タックル中 : https://github.com/otiai10/kanColleWidget/issues/267

# Adobe Shockwave Playerがクラッシュする
現在タックル中 : https://github.com/otiai10/kanColleWidget/issues/269

# [LAUNCH APP]ボタンがｳﾝともｽﾝとも言わねぇ
長押ししてみてください。わりとマジです。

# ウィジェットサイズが変だ
ブラウザが独自で持っているzoomの値が悪さしてることがあります。Chromeのメニュー→表示→実際のサイズ を選択してみてください。

関連 : https://github.com/otiai10/kanColleWidget/issues/197

# 通知アイコンが小さくなるんだけど
Windowsで、指定する画像サイズが大きすぎるとなるようです。
詳細：https://github.com/otiai10/kanColleWidget/issues/186

# 描画がフリーズする
Flashの描画止まる現象ですが、表面の描画が止まってるだけなので、特にプレー上 内部は問題無く動いてます。ウィンドウ内でスクロールしたり、リサイズしたりして、画面に刺激を与えるとFlashの描画が再開されます。応急手当てですが、お試し下さい

関連 : https://github.com/otiai10/kanColleWidget/issues/274

# スクショのショートカットが効かねえんだわ
スクショのショートカットは、APPモードでは[0.6.0.2](https://github.com/otiai10/kanColleWidget/releases/tag/v0.6.0.2)、WHITEモードでは[1.3.8.1](https://github.com/otiai10/kanColleWidget/releases/tag/v1.3.8.1)から利用できるようになっています。

しかし、再インストール・再起動でも全く反応が無い場合は、以下のことを試してみてください。

1. Chrome拡張機能管理画面`chrome://extensions/`へ行く
2. 一番下にある[キーボードショートカット](https://pbs.twimg.com/media/Bqs2GFtCYAE1sVz.png)を押す
3. ごにょごにょする

# ツールバーのアイコンが猫娘なんだわ

Windowsの問題っぽい？

<blockquote class="twitter-tweet" lang="ja"><p><a href="https://twitter.com/otiai10">@otiai10</a> おはようですー。タスクバーのアイコン変わってしまう件、自己解決しました。タスクバーアイコン右クリック-&gt;艦これウィジェットを右クリック-&gt;プロパティを開く-&gt;ショートカットタブの[アイコンの変更]　で任意のアイコンに変更できました。</p>&mdash; ともき@11/13-18写真展 (@xtomoki) <a href="https://twitter.com/xtomoki/status/509500349992796161">2014, 9月 10</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

# Twitter連携で投稿できねえんだけど

認証が古い気がします。リッチな設定から[スクショ撮った画像をツイッター連携で投稿する]のチェックボックスを1回外して、もっかいやってみてください

# 艦これウィジェットの窓だけ音声をミュートしたい

- `chrome://extensions` のページに行く
- 最下部の `keyboard shortcuts` をクリック
- 好きなように設定

![screen shot 2016-08-13 at 1 13 49 am](https://cloud.githubusercontent.com/assets/931554/17629090/99f50b6a-60f3-11e6-8bdc-d6b0229175d1.png)

see also https://github.com/otiai10/kanColleWidget/issues/361
