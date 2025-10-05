# 共鳴型夕焼けダッシュボード

効率と人間性を調和させる躍動的な仕組み

## 🌟 特徴

- **クラウドデータベース対応**: Firebase Firestoreを使用して、複数デバイスから同じデータにアクセス可能
- **リアルタイム同期**: 変更がすぐに反映される
- **オフライン対応**: Firebase未設定の場合、ローカルストレージで動作
- **複数ユーザー対応**: ユーザーごとのデータ管理
- **カスタマイズ可能**: 組織標準設定と個人設定を切り替え可能

## 📋 必要なもの

- Webブラウザ（Chrome, Firefox, Safari, Edgeなど）
- Firebaseアカウント（無料プランで利用可能）

## 🚀 セットアップ手順

### 1. Firebaseプロジェクトを作成

1. [Firebase Console](https://console.firebase.google.com/) にアクセス
2. 「プロジェクトを追加」をクリック
3. プロジェクト名を入力（例: `resonance-dashboard`）
4. Googleアナリティクスは必要に応じて有効化（スキップ可能）
5. プロジェクトを作成

### 2. Webアプリを追加

1. プロジェクトのホーム画面で「Web」アイコン（</>）をクリック
2. アプリのニックネームを入力（例: `共鳴ダッシュボード`）
3. 「Firebase Hostingも設定する」はチェック不要
4. 「アプリを登録」をクリック
5. 表示される **Firebase設定オブジェクト** をコピー

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdefghijklmnop"
};
```

### 3. Cloud Firestoreを有効化

1. 左メニューから「Firestore Database」を選択
2. 「データベースの作成」をクリック
3. セキュリティルールを選択：
   - **本番環境モード**: セキュアだが、ルールの設定が必要
   - **テストモード**: 30日間は誰でも読み書き可能（開発用）
4. ロケーションを選択（`asia-northeast1`（東京）を推奨）
5. 「有効にする」をクリック

### 4. セキュリティルールの設定（推奨）

テストモードで開始した場合、30日後にアクセスできなくなります。以下のルールを設定することを推奨します：

1. Firestoreの「ルール」タブを開く
2. 以下のルールを貼り付け：

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // ユーザーデータ：全員が読み書き可能
    match /users/{userId} {
      allow read, write: if true;
      
      // ユーザーの振り返りデータ
      match /reflections/{reflectionId} {
        allow read, write: if true;
      }
    }
    
    // 組織設定：全員が読み書き可能
    match /organizationSettings/{settingId} {
      allow read, write: if true;
    }
  }
}
```

> ⚠️ **注意**: 上記のルールは誰でもアクセス可能です。本番環境では認証を追加することを推奨します。

### 5. アプリケーションにFirebase設定を追加

1. `index.html` を開く
2. 621行目付近の以下の部分を見つける：

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY_HERE",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

3. ステップ2でコピーしたFirebase設定を貼り付け
4. ファイルを保存

### 6. アプリケーションを起動

1. `index.html` をブラウザで開く
2. ブラウザのコンソール（F12キー）を開いて確認：
   - ✅ 成功: `✅ Firebase接続成功！クラウドデータベースを使用します`
   - ⚠️ 未設定: `⚠️ Firebase未設定。ローカルストレージを使用します`

## 📊 データ構造

### Firestore コレクション構造

```
users (collection)
  └── {userId} (document)
      ├── name: string
      ├── settings: map
      │   ├── efficiency: number
      │   └── humanity: number
      ├── resonanceSettings: map
      │   ├── usePersonal: boolean
      │   └── settings: map
      ├── createdAt: timestamp
      └── updatedAt: timestamp
      └── reflections (subcollection)
          └── {reflectionId} (document)
              ├── date: timestamp
              ├── timestamp: timestamp
              ├── color: string
              ├── selectedColor: string
              ├── sunset: string
              ├── gradientColors: array
              ├── gradientAngle: number
              ├── light: string
              ├── finalMixedColor: string
              ├── mixedColors: array
              ├── efficiency: number
              └── humanity: number

organizationSettings (collection)
  └── resonance (document)
      ├── colors: map
      └── updatedAt: timestamp
```

## 🌐 Googleサイトへの公開方法

### オプション1: Firebase Hostingを使用（推奨）

1. Firebase CLIをインストール：
```bash
npm install -g firebase-tools
```

2. ログイン：
```bash
firebase login
```

3. プロジェクトディレクトリで初期化：
```bash
firebase init hosting
```

4. デプロイ：
```bash
firebase deploy --only hosting
```

5. 表示されるURLにアクセス（例: `https://your-project.web.app`）

### オプション2: GitHub Pagesを使用

1. GitHubリポジトリを作成
2. `index.html`をプッシュ
3. リポジトリ設定 → Pages → ソースを選択
4. 公開URLからアクセス

### オプション3: Googleサイトにiframeで埋め込み

1. 上記いずれかの方法でホスティング
2. Googleサイトを開く
3. 「埋め込み」→「URL」でホスティングURLを入力

## 🔧 トラブルシューティング

### Firebaseに接続できない

- ブラウザのコンソールでエラーメッセージを確認
- Firebase設定が正しく貼り付けられているか確認
- Firestoreが有効化されているか確認
- セキュリティルールが正しく設定されているか確認

### データが保存されない

- ブラウザのコンソールでエラーを確認
- Firestoreのセキュリティルールを確認
- ネットワーク接続を確認

### ローカルストレージモードで動作している

- `firebaseConfig`の`apiKey`が`"YOUR_API_KEY_HERE"`のままになっていないか確認
- Firebase設定が正しいか確認

## 📱 使い方

1. **ユーザーを作成**: 「＋ 新規ユーザー」ボタンからユーザーを追加
2. **ユーザーを選択**: ドロップダウンからユーザーを選択
3. **スライダー調整**: 効率性と人間性のバランスを調整
4. **振り返り記録**: 「今日の振り返りを始める」から記録を保存
5. **データ確認**: 「📋 データ一覧表示」で過去のデータを確認
6. **共鳴設定**: 「⚙️ 共鳴設定」で感情の色をカスタマイズ

## 💡 ヒント

- **複数デバイスで同期**: 同じFirebase設定を使えば、PC・スマホ・タブレットで同じデータにアクセス可能
- **チームで共有**: Firebase設定を共有すれば、チーム全体でデータを共有できます
- **バックアップ**: 「📥 データエクスポート」で定期的にバックアップを取得
- **CSV出力**: データ一覧画面から CSV形式でエクスポート可能

## 🔒 セキュリティに関する注意

現在の実装は開発・個人利用向けです。以下の場合は追加のセキュリティ対策が必要です：

- **機密情報を扱う場合**: Firebase Authenticationで認証を追加
- **複数の組織で使用する場合**: ユーザーごとにアクセス権を設定
- **本番環境で使用する場合**: Firestoreセキュリティルールを厳密に設定

## 📄 ライセンス

このプロジェクトは自由に使用・改変できます。

## 🤝 サポート

質問や問題がある場合は、Firebaseの公式ドキュメントを参照してください：
- [Firebase Documentation](https://firebase.google.com/docs)
- [Firestore Documentation](https://firebase.google.com/docs/firestore)

---

**開発**: 共鳴型夕焼けダッシュボードチーム  
**バージョン**: 2.0（Firebase対応版）

