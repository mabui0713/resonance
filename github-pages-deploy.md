# GitHub Pagesへの公開手順

## 前提条件
- GitHubアカウント
- Gitがインストールされている

---

## 方法1: GitHub Desktop使用（簡単）

### 1. GitHubでリポジトリ作成
1. https://github.com にアクセス
2. 「New repository」をクリック
3. リポジトリ名を入力（例：`resonance-dashboard`）
4. 「Public」を選択
5. 「Create repository」

### 2. GitHub Desktopでアップロード
1. GitHub Desktopを開く（なければダウンロード：https://desktop.github.com/）
2. 「Add」→「Add Existing Repository」
3. プロジェクトフォルダを選択
4. 「Publish repository」

### 3. GitHub Pagesを有効化
1. GitHubのリポジトリページを開く
2. 「Settings」→「Pages」
3. Source: `main` branch を選択
4. 「Save」

### 4. URLを取得
数分後、以下のURLで公開されます：
```
https://your-username.github.io/resonance-dashboard/
```

---

## 方法2: コマンドライン

### 1. Gitリポジトリの初期化
```powershell
git init
git add .
git commit -m "Initial commit"
```

### 2. GitHubリポジトリに接続
GitHubで作成したリポジトリのURLを使用：
```powershell
git remote add origin https://github.com/your-username/resonance-dashboard.git
git branch -M main
git push -u origin main
```

### 3. GitHub Pagesを有効化
- GitHubのリポジトリページ → Settings → Pages
- Source: `main` branch

---

## 更新方法

### GitHub Desktop
1. ファイルを変更
2. GitHub Desktop で「Commit」
3. 「Push origin」

### コマンドライン
```powershell
git add .
git commit -m "Update files"
git push
```

数分で変更が反映されます。

---

## カスタムドメインの設定

1. リポジトリに `CNAME` ファイルを作成
2. ファイル内容：
   ```
   yourdomain.com
   ```
3. ドメインのDNS設定で、GitHubのIPアドレスを指定

詳細：https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site

---

## 注意点

### ⚠️ Firebaseの設定情報
`index.html`にFirebaseの設定が含まれていますが、これは公開情報なので問題ありません。
Firestoreのセキュリティルールで適切にアクセス制御してください。

### ⚠️ プライベートリポジトリ
無料アカウントでもプライベートリポジトリでGitHub Pagesを使えます。

---

## メリット
- ✅ 完全無料
- ✅ バージョン管理
- ✅ 自動デプロイ
- ✅ HTTPS対応
- ✅ マイク録音機能が動作

---

## 参考リンク
- GitHub Pages公式: https://pages.github.com/
- ドキュメント: https://docs.github.com/pages

