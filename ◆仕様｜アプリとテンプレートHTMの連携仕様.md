## アプリ内でプレイヤーやスコア等を更新した際の挙動
- アプリ実行ファイルの親フォルダを辿り、scoreboard.html ファイルが存在するフォルダを探す
- そのフォルダにアプリで設定した内容を記述した streamcontrol.json を保存
- ファイル保存後、scoreboard.js が json の変更を検知してHTMLに反映

## stremacontrol.json 書式
```json
{
 "stage": "水曜フリプ",
 "pName1": "ガンズ",
 "pName2": "NIM",
 "pScore1": "792",
 "pScore2": "998",
 "pTwitter1": "@PTARMI_GANS",
 "pTwitter2": "@NimTak",
 "pCountry1": "blk",
 "pCountry2": "blk",
 "timestamp": "1656151419511"
}
```

プロパティ | サンプル値 | 解説
-- | -- | --
stage | "水曜フリプ" | 大会・イベント名など中央に表示される文字改行位置に</br>タグを挿入複数行時のフォントサイズ調整に <font size=##> タグを設定
pName1 | "ガンズ" | 1P の名前
pName2 | "NIM" | 2P の名前
pScore1 | 792 | 1P のスコア（最大4桁の半角数字）
pScore2 | 999 | 2P のスコア（最大4桁の半角数字）
pScore2 | 998 | 2P のスコア（最大4桁の半角数字）
pTwitter1 | @PTARMI_GANS | 1P のサブ情報（twitterアカ等）
pTwitter2 | @NimTak | 2P のサブ情報（twitterアカ等）
pCountry1 | "blk" | 国旗など（ビグテト配信専用 固定画像）
pCountry2 | "blk" | 国旗など（ビグテト配信専用 固定画像）
timestamp | "1656151419511" | ファイル保存時刻(long)

- 保存する度に timestamp を変更することでテンプレートHTMLが更新される
