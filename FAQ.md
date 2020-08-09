# v3の機能について

## v3のバグ報告・フィードバックはどこからすればいい？

[GitHubでissueを立て](https://github.com/KanCraft/kanColleWidget/issues/new)るか[艦これウィジェットちゃん](https://twitter.com/KanColleWidget)にリプライを送ってください

GitHub Issuesに上がっているものが優先的に対応されるのでTwitterでのリプライはGitHubを使えない場合の補助として考えてください

## 急にUIが変わったんだけど？

2020/08/08にv3がストアリリースされました

## 〇〇は再実装しないの？

[Issues](https://github.com/KanCraft/kanColleWidget/issues)になければ[フィードバックをください](#v3のバグ報告・フィードバックはどこからすればいい？)

(技術的・ルール的に無理だったりして実装できないこともあります)

## v3のバグ報告・フィードバックはどこからすればいい？

## 窓内スクショ・ミュートボタンはどこ？

![画面内ボタン](https://user-images.githubusercontent.com/24819529/89711869-fb88fe80-d9c7-11ea-86d0-a0e55046308b.png)

ウィンドウ右上になければ⚙️ > "ゲーム内の便利ボタン" > "ゲーム画面スクショ(ミュート)ボタンを表示する" がオンになっているか確認してください

## 大破進撃窓のキャプチャに失敗する

大破進撃窓はウィンドウ内をクリックしてから時間差でキャプチャしているので、リザルト画面を連続してクリックしたときなどキャプチャに失敗することがあります

## 建造タイマー・修復タイマーの時間取得に失敗する

建造タイマーや修復タイマーは建造開始(入渠開始)してから時間表示部分をキャプチャしてOCRで値を読み取っているので、複数の艦娘を入渠させたときなどに値読み取りに失敗することがあります

どうしても繰り返し失敗するときはキャプチャ範囲がずれている可能性があるので、[GitHubでissueを立ててください](https://github.com/KanCraft/kanColleWidget/issues)

# 手動でChrome拡張をアップデートしたい

Chromeの拡張機能は、[GoogleChromeのポリシー](https://developer.chrome.com/extensions/autoupdate)にのっとってChrome再起動時に[自動でアップデート](https://support.google.com/chrome_webstore/answer/1054246?hl=ja)されるようになっています。しかし、今すぐ手動でアップデートしたい場合は、以下の手順に従ってやってみてください。

1. Chromeブラウザでアドレス欄に`chrome://extensions`と入力してアクセスする
2. 右上の`デベロッパー モード`のチェックボックスにチェックを入れる
3. すぐ下に現れる`拡張機能を今すぐ更新`をクリックする