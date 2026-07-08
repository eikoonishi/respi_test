# 呼吸のしくみクイズ（生命科学C）

各自のスマホで遊べる、呼吸器系（Human Biology 第10章）の4択クイズゲームです。
サーバー不要の**静的Webアプリ**（HTML1枚）で、回答データはどこにも送信されません。

- ファイル：`index.html`（メインの4択クイズ・18問）
- ファイル：`vitals.html`（アドバンス：**動く患者モニター**を読み取る6症例。トップの「🩺 アドバンス」ボタンから移動）
- どちらもダブルクリックでそのままブラウザで動きます／スコア・制限時間つき

> `index.html` と `vitals.html` は同じフォルダに入れて一緒にアップロードしてください（アドバンスへのリンクが同じフォルダ内の `vitals.html` を指しています）。

---

## まず動作確認（デプロイ前）
`index.html` を**ダブルクリック**すると、お使いのブラウザで実際に遊べます。問題の見え方をここで確認してください。

問題の追加・修正は、`index.html` の中ほどにある **`QUESTIONS` の配列**を編集するだけです。
```
{q:"問題文", choices:["正解","ダミー","ダミー","ダミー"], answer:0, explain:"解説"}
```
※ `answer` は正解の選択肢の番号（0＝1つめ）。本番では選択肢が自動でシャッフルされます。

---

## GitHub → Vercel 公開手順（ブラウザだけでOK）

### ① GitHub にアップロード
1. https://github.com にログイン（アカウントが無ければ作成）
2. 右上「＋」→ **New repository**
3. 名前を `respiration-quiz` などにして **Public** を選び **Create repository**
4. 作成後の画面で **「uploading an existing file」** をクリック
5. `index.html`（と `README.md`）をドラッグ＆ドロップ → **Commit changes**

### ② Vercel でデプロイ
1. https://vercel.com に **「Continue with GitHub」** でログイン
2. **Add New… → Project**
3. さきほどの `respiration-quiz` リポジトリの **Import** をクリック
4. 設定はそのまま（Framework Preset は Other/なしでOK）→ **Deploy**
5. 数十秒で公開されます。学生に配るのは、プロジェクト画面上部に出る **本番URL（Production）**です
   例：`https://respiration-quiz.vercel.app`（ランダムな文字列は付きません）
   - デプロイごとのハッシュ付きURL（`...-a1b2c3-...vercel.app`）は履歴用なので配布には使いません
   - この名前が既に使われていて避けたい場合は、**Settings → General → Project Name** を固有名（例：`resp-quiz-tohoku`）に変えると、そのクリーンなURLになります

### ③ QRコードにする
発行されたURLをQRコードにして、スライドや黒板に表示します。
- **Chrome**：そのURLを開き、アドレスバーを右クリック →「このページのQRコードを作成」
- または「QRコード 作成」で検索して無料生成サイトにURLを貼る

当日は、学生が各自スマホでQRを読み取り → 「スタート」で開始。

---

## 更新のしかた
`index.html` を編集して GitHub に上げ直す（Upload で上書き Commit）と、**Vercel が自動で再デプロイ**します。URLはそのままです。

## メモ
- 個人情報・回答は端末内だけで処理され、外部送信なし
- ニックネーム欄は任意（結果画面のスクショ用）
- オフラインでも一度読み込めば動作
