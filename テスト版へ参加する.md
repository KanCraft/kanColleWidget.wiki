# 概要

艦これウィジェットv3開発版(alpha)を使用する上でのTipsおよび注意点

# 艦これウィジェットv3alphaを使う方法

1. [Googleグループ](https://groups.google.com/forum/#!forum/kcwidget)に参加する
1. [Chrome ウェブストア](https://chrome.google.com/webstore/detail/test-%E8%89%A6%E3%81%93%E3%82%8C%E3%82%A6%E3%82%A3%E3%82%B8%E3%82%A7%E3%83%83%E3%83%88/egkgleinehaapbpijnlpbllfeejjpceb)からダウンロードする

### zipファイルをダウンロードして使用する方法

[Releaseページ](https://github.com/otiai10/kanColleWidget/releases/latest)からzipファイルをダウンロードして使用することもできます。

1. [Releaseページ](https://github.com/otiai10/kanColleWidget/releases/latest)からビルド済みのzipファイル(`kcwidget.zip`)をダウンロードする
1. ダウンロードしたzipファイルを解凍する
1. Google Chromeを開き、**拡張機能一覧**(`chrome://extensions/`)を開く
1. [ディベロッパーモード]をオンにする(ver.83.0.4103.116の場合ナビゲーションバー右)
    - 参考: 📄[FAQ > 手動でChrome拡張をアップデートしたい · KanCraft/kanColleWidget Wiki](https://github.com/KanCraft/kanColleWidget/wiki/FAQ#%E6%89%8B%E5%8B%95%E3%81%A7chrome%E6%8B%A1%E5%BC%B5%E3%82%92%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88%E3%81%97%E3%81%9F%E3%81%84)
1. [パッケージ化されていない拡張機能を読み込む]をクリックし、艦これウィジェットのフォルダを指定する(例: `C:¥My Documents¥release¥kcwidget`)
    - 拡張機能バーにアイコンが表示されない場合は、艦これウィジェットが有効化されている(スイッチが青になっている)か確認してください

*▼Releaseページのダウンロード用ファイル(閉じている場合はAssetsをクリックして展開)*

<img width="800" alt="assets > kcwidget.zip" src="https://user-images.githubusercontent.com/24819529/87521600-90495680-c6bf-11ea-89db-0ee6589e61a9.png">

*▼拡張機能一覧で解凍したフォルダを読み込んだ状態*

<img width="512" alt="拡張機能一覧" src="https://user-images.githubusercontent.com/24819529/87523146-832d6700-c6c1-11ea-879b-28b36dec3c01.png">

## v3alpha使用上の注意

- v2とv3の両方をインストールしているブラウザでv2を使用するときは(v3がv2に干渉するため)**v3をオフにする**
    - [拡張機能の管理]>[オフ]
- v3をアップデートした際は母港などで一旦艦これウィジェットを閉じて開き直す
    - >Chrome拡張は「ウェブページに常駐するタイプのスクリプト」と「バックグラウンドで動くスクリプト」の２種類があり、自動で更新されるのは後者だけです。もしChrome拡張のバージョンが上がったら、前者も更新するために、ゲーム画面をいっぺん閉じて、右上から開き直してください（ゲームの挙動とは関係無いので、出撃終了後とかでもだいじょうぶです）。 [👉Googleグループのトピック](https://groups.google.com/d/msg/kcwidget/Rmg42-rC2Bs/TpUxhNfLCwAJ)

## バグ報告について

フィードバックはGoogleグループにトピックを立てて行う

- スクリーンショットや開発者ツールのログの添付があるととてもありがたいです
    - 開発者ツールの見方: [👉Googleドキュメントのトピック](https://groups.google.com/d/msg/kcwidget/fW7N-FpA20I/ebBETAkUCwAJ)
- OS依存の可能性がある場合UserAgentの記載があるととてもありがたいです
    - [このページ](http://www.ugtop.com/spill.shtml)の「現在のブラウザー」のコピペでOK

## v3版の開発方針

<blockquote class="twitter-tweet" data-lang="ja"><p lang="ja" dir="ltr">「アルファ版のテスト」っていうのは「開発段階のプロダクトに要望やバグのフィードバックをもらう」ことが目的なので、そういうつもりがなくて単に「最良のUX」だけを享受したいお客様はリリース版使っといてください、ということに過ぎないです。<a href="https://twitter.com/hashtag/%E8%89%A6%E3%81%93%E3%82%8C%E3%82%A6%E3%82%A3%E3%82%B8%E3%82%A7%E3%83%83%E3%83%88?src=hash&amp;ref_src=twsrc%5Etfw">#艦これウィジェット</a></p>&mdash; エロリツイート先生 (@otiai10) <a href="https://twitter.com/otiai10/status/1043724903927623680?ref_src=twsrc%5Etfw">2018年9月23日</a></blockquote>
<blockquote class="twitter-tweet" data-conversation="none" data-lang="ja"><p lang="ja" dir="ltr">なお、v3に関しては、僕自身「艦これ」をそんなに日常的にやってないので、<br><br>1. 技術的に面白そうなことをやる<br>2. 少数の人のためにやる<br><br>ということを心がけています。もうユーザー数を増やすつもりも無いですし、ゆっくりと良いものを公開していければいいな、と思っています。<a href="https://twitter.com/hashtag/%E8%89%A6%E3%81%93%E3%82%8C%E3%82%A6%E3%82%A3%E3%82%B8%E3%82%A7%E3%83%83%E3%83%88?src=hash&amp;ref_src=twsrc%5Etfw">#艦これウィジェット</a></p>&mdash; エロリツイート先生 (@otiai10) <a href="https://twitter.com/otiai10/status/1043726816752463872?ref_src=twsrc%5Etfw">2018年9月23日</a></blockquote>