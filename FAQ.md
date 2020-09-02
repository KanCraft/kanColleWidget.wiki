# v3の機能について

## v3のバグ報告・フィードバックはどこからすればいい？

[GitHubでissueを立て](https://github.com/KanCraft/kanColleWidget/issues/)てください

## 艦これウィジェットちゃん`@KanColleWidget`にリプライじゃダメなの？

[艦これウィジェットちゃん](https://twitter.com/KanColleWidget)は近代化改修によって**ほぼ自動化されました**

バグ報告・要望は[GitHubでissueを立て](https://github.com/KanCraft/kanColleWidget/issues/)てください

## 急にUIが変わったんだけど？

2020/08/08にv3がストアリリースされました

## 〇〇は再実装しないの？

[Issues](https://github.com/KanCraft/kanColleWidget/issues)になければ[フィードバックをください](#v3のバグ報告・フィードバックはどこからすればいい)

(技術的・ルール的に無理だったりして実装できないこともあります)

## v2に戻せないの？

どうしてもv2を使いたい場合はこれらのページが参考になります

- [ひきつづきv1を使いつづける方法 · KanCraft/kanColleWidget Wiki](https://github.com/KanCraft/kanColleWidget/wiki/%E3%81%B2%E3%81%8D%E3%81%A4%E3%81%A5%E3%81%8Dv1%E3%82%92%E4%BD%BF%E3%81%84%E3%81%A4%E3%81%A5%E3%81%91%E3%82%8B%E6%96%B9%E6%B3%95)
- [v3開発版使用に関するTips > zipファイルをダウンロードして使用する方法 · KanCraft/kanColleWidget Wiki](https://github.com/KanCraft/kanColleWidget/wiki/v3%E9%96%8B%E7%99%BA%E7%89%88%E4%BD%BF%E7%94%A8%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8BTips#zip%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%81%97%E3%81%A6%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)

v2の最終リリース: [Release 2.1.8 · KanCraft/kanColleWidget](https://github.com/KanCraft/kanColleWidget/releases/tag/2.1.8)

v2のコードが今後メンテされることはないので、v3で不足している機能については是非[フィードバックをください](#v3のバグ報告・フィードバックはどこからすればいい)

## ダッシュボードの機能を教えて

*NOTE*: v3.0.2現在

![スクリーンショット 2020-08-09 15 40 08](https://user-images.githubusercontent.com/24819529/89726722-b82aa080-da58-11ea-9c12-fac5399da1d5.png)

- ⚓️ボタン: クリックでスクリーンショット(ウィジェットウィンドウ内)
- 遠征/入渠/建造タイマー: 終了時刻を表示、クリックで手動入力/削除、オンマウスで詳細表示
- 疲労回復タイマー: デフォルト15分設定、オンマウスで詳細表示、クリックで削除

一部機能はオプション画面から設定変更できます。欲しいオプションがあれば[フィードバックをください](#v3のバグ報告・フィードバックはどこからすればいい)

## ダッシュボードの大きさを変えたい

幅と高さは手動で変更でき、維持されます

## スクリーンショットはどうやって撮れる？

- ダッシュボードの ⚓️ をクリックする
- 窓内スクショボタン 📷 をクリックする

## 窓内スクショ・ミュートボタンはどこ？

ウィンドウ右上にカーソルを移動すると表示されます

![画面内ボタン](https://user-images.githubusercontent.com/24819529/89711869-fb88fe80-d9c7-11ea-86d0-a0e55046308b.png)

ウィンドウ右上になければ⚙️ > "ゲーム内の便利ボタン" > "ゲーム画面スクショ(ミュート)ボタンを表示する" がオンになっているか確認してください

## 大破進撃窓のキャプチャに失敗する

大破進撃窓はウィンドウ内をクリックしてから時間差でキャプチャしているので、リザルト画面を連続してクリックしたときなどキャプチャに失敗することがあります。慌てず操作してください

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">私は連打癖があるんですが、艦これウィジェットの大破進撃防止窓で、2枚目みたいに第一艦隊が重複したり3枚目みたいにそもそもキャプチャタイミングがずれる人はシャッター〜リザルト画面で連打していないか気をつけるといいかもしれませんね(「次」が出てからクリックしていると1枚目のようになる) <a href="https://t.co/vJIcSasa3U">pic.twitter.com/vJIcSasa3U</a></p>&mdash; wifeofvillon (@wifeofvillon) <a href="https://twitter.com/wifeofvillon/status/1292344692302950401?ref_src=twsrc%5Etfw">August 9, 2020</a></blockquote>

## 建造タイマー・修復タイマーの時間取得に失敗する

建造タイマーや修復タイマーは建造開始(入渠開始)してから時間表示部分をキャプチャしてOCRで値を読み取っているので、連続して間をおかず複数の艦娘を入渠させたときなどに値読み取りに失敗することがあります。慌てず操作してください

どうしても繰り返し失敗するときはキャプチャ範囲がずれている可能性があるので、[GitHubでissueを立ててください](https://github.com/KanCraft/kanColleWidget/issues)

## ショートカットキーが以前のように動かない

拡張機能 > キーボードショートカット(chrome://extensions/shortcuts)から再割り当てして動くか確認してください(3.0.5の時点でスクショのみ対応しています)

<img width="673" alt="スクリーンショット 2020-08-14 15 41 03" src="https://user-images.githubusercontent.com/24819529/90232224-4d61d680-de57-11ea-8ff1-6aeafaa8245c.png">

### Windows10でShift+Ctrl+0が使えない

Windows10では `Shift+Ctrl+0` が、「艦これウィジェット」に限らず他のアプリケーションでも機能しないことがあるようです。これはWindows10のIMEの仕様変更によるものだとされています。

Windows10ユーザーは他のショートカットキーを割り当ててください。

参考:[Windows10で「Ctrl+Shift+0」が効かない件について - やしへいのメモ帳](https://yashihei.hatenablog.com/entry/2019/03/18/235304)

## ウィジェット画面を最前面に表示したい

過去に艦これウィジェットでの実装は難しいと判断されています。: [ウィジェット画面の最前面固定 · Issue #1021 · KanCraft/kanColleWidget](https://github.com/KanCraft/kanColleWidget/issues/1021)

任意のアプリを最前面に表示するフリーソフトが存在するので検索してみてください。

# 手動でChrome拡張をアップデートしたい

Chromeの拡張機能は、[GoogleChromeのポリシー](https://developer.chrome.com/extensions/autoupdate)にのっとってChrome再起動時に[自動でアップデート](https://support.google.com/chrome_webstore/answer/1054246?hl=ja)されるようになっています。しかし、今すぐ手動でアップデートしたい場合は、以下の手順に従ってやってみてください。

1. Chromeブラウザでアドレス欄に`chrome://extensions`と入力してアクセスする
2. 右上の`デベロッパー モード`のチェックボックスにチェックを入れる
3. すぐ下に現れる`拡張機能を今すぐ更新`をクリックする