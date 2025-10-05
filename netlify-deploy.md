# Netlifyへの公開手順（超簡単！）

## 方法1: ドラッグ&ドロップ（最も簡単）

### 1. Netlifyにアクセス
https://www.netlify.com/

### 2. サインアップ
- 「Sign up」をクリック
- GitHubまたはメールアドレスで無料登録

### 3. サイトをデプロイ
1. ダッシュボードで「Add new site」をクリック
2. 「Deploy manually」を選択
3. `index.html`をドラッグ&ドロップ
4. 数秒で公開完了！

### 4. URLを取得
- 自動生成されたURL（例：`https://your-site-name.netlify.app`）
- カスタムドメインも設定可能

---

## 方法2: Netlify CLI（コマンドライン）

### 1. Netlify CLIのインストール
```powershell
npm install -g netlify-cli
```

### 2. ログイン
```powershell
netlify login
```

### 3. デプロイ
```powershell
netlify deploy
```

質問に答えて進める：
- **Create & configure a new site?** → Yes
- **Team** → 選択
- **Site name** → 任意の名前
- **Publish directory** → `.`

### 4. 本番デプロイ
```powershell
netlify deploy --prod
```

---

## 更新方法

### ドラッグ&ドロップ方式
- Netlifyダッシュボードの「Deploys」タブ
- 更新したファイルをドラッグ&ドロップ

### CLI方式
```powershell
netlify deploy --prod
```

---

## メリット
- ✅ 無料
- ✅ 超簡単（技術知識不要）
- ✅ 自動HTTPS
- ✅ CDN配信（世界中で高速）
- ✅ カスタムドメイン対応
- ✅ マイク録音機能が動作

---

## カスタムドメインの設定
1. Netlifyダッシュボード → Site settings
2. Domain management → Add custom domain
3. DNSレコードを設定（手順が表示されます）

---

## 参考リンク
- Netlify公式: https://www.netlify.com/
- ドキュメント: https://docs.netlify.com/

