(English follows)

# 概要

艦これウィジェットv3開発版(alpha)を使用する上でのTipsおよび注意点

# 艦これウィジェットv3alphaを使う方法

1. [Googleグループ](https://groups.google.com/forum/#!forum/kcwidget)に参加する
1. [Chrome ウェブストア](https://chrome.google.com/webstore/detail/test-%E8%89%A6%E3%81%93%E3%82%8C%E3%82%A6%E3%82%A3%E3%82%B8%E3%82%A7%E3%83%83%E3%83%88/egkgleinehaapbpijnlpbllfeejjpceb)からダウンロードする

### zipファイルをダウンロードして使用する方法

*NOTE*: 将来的に対応

[Releaseページ](https://github.com/otiai10/kanColleWidget/releases)からzipファイルをダウンロードして使用することもできます。

*TODO*: ファイル名・ディレクトリ名をCIに合わせて修正

1. [Releaseページ](https://github.com/otiai10/kanColleWidget/releases)からビルド済みのzipファイル(`XXXXX.zip`)をダウンロードする
1. ダウンロードしたzipファイルを解凍する
1. Google Chromeを開き、[拡張機能一覧](chrome://extensions/)を開く
1. [パッケージ化されていない拡張機能を読み込む]をクリックし、艦これウィジェットのフォルダを選択する(例: `C:¥My Documents¥kanColleWidget`)

拡張機能バーにアイコンが表示されない場合は、艦これウィジェットが有効化されている(スイッチが青になっている)か確認してください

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

---

# How to use staging version app

1. join the [Google group](https://groups.google.com/forum/#!forum/kcwidget)
1. install from [Chrome web store](https://chrome.google.com/webstore/detail/test-%E8%89%A6%E3%81%93%E3%82%8C%E3%82%A6%E3%82%A3%E3%82%B8%E3%82%A7%E3%83%83%E3%83%88/egkgleinehaapbpijnlpbllfeejjpceb)

## attention

- Turn off v3 app when you use v2 if you install both of v2 and v3 apps to your browser
- Close and restart v3 window when you update v3 app (to load new scripts)

## How to give your feedbacks

You can open new topic in the [user group](https://groups.google.com/forum/#!forum/kcwidget) to give feedbacks to other testers and developers.

It'll be helpful: attach screenshots or logs of developer tools (NOT Required!)

enjoy your cruise!
