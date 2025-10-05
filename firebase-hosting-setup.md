# Firebase Hostingへの公開手順

## 1. Firebase CLIのインストール

### Windowsの場合
PowerShellで以下を実行：

```powershell
npm install -g firebase-tools
```

または、公式インストーラーをダウンロード：
https://firebase.google.com/docs/cli

---

## 2. Firebaseにログイン

```powershell
firebase login
```

ブラウザが開いてGoogleアカウントでログインします。

---

## 3. プロジェクトの初期化

プロジェクトフォルダで実行：

```powershell
firebase init hosting
```

### 質問への回答：
1. **既存のプロジェクトを使用しますか？** → Yes
2. **プロジェクトを選択** → `resonance-dashboard-62e9e`
3. **public directoryは？** → `.` (現在のフォルダ)
4. **Single-page appとして設定？** → Yes
5. **index.htmlを上書き？** → **No** (重要！)
6. **GitHubとの自動デプロイ？** → No

---

## 4. 公開

```powershell
firebase deploy --only hosting
```

完了すると、URLが表示されます：
```
✔ Deploy complete!
Hosting URL: https://resonance-dashboard-62e9e.web.app
```

---

## 5. アクセス

表示されたURLにアクセスすれば、公開完了です！

---

## 📝 その後の更新方法

ファイルを変更したら：

```powershell
firebase deploy --only hosting
```

数秒で更新が反映されます。

---

## 🔒 Firebase Hostingの設定

### カスタムドメインの設定（オプション）

Firebase Consoleで設定可能：
1. Hosting → ドメインを追加
2. 独自ドメインを設定（例：yourdomain.com）

### セキュリティルールの確認

Firestoreのセキュリティルールが適切に設定されているか確認してください。

---

## トラブルシューティング

### `firebase: command not found` エラー
- Node.jsがインストールされていない可能性があります
- https://nodejs.org/ からインストールしてください

### デプロイエラー
- `firebase login` でログインしているか確認
- プロジェクトIDが正しいか確認

---

## 参考リンク
- Firebase Hosting公式ドキュメント: https://firebase.google.com/docs/hosting

