# がばいアグリマーケット

規格外野菜の出品・検索・注文とレシピ提案を扱う、農業マッチングのWebアプリです。このリポジトリの実装を説明しており、共同開発先の別リポジトリやデプロイ環境と同じ状態であることは保証しません。

## 主な画面

- `/`: サービス紹介と野菜の一覧
- `/search`: 野菜の検索
- `/item/[id]`: 商品の詳細
- `/sell`: 出品
- `/checkout/[id]`: 注文情報の入力と登録
- `/recipe`、`/recipe/[id]`: レシピ一覧・詳細
- `/mypage`、`/admin`: 利用者・管理向け画面

Next.js、React、TypeScript、Firebase、Gemini APIを使用します。

## ローカル開発

Node.js 20.9以上とnpmを用意し、リポジトリのルートで実行します。

```sh
npm ci
npm run dev
```

http://localhost:3000/ を開きます。終了は Ctrl+C です。必要な外部サービスの設定は以下を参照してください。

```sh
npm run lint
npm run build
npm start
```

`npm start` はビルド後に実行します。

## 外部サービスの設定

Firebaseの接続設定は `.env.local` に保存します。

- `NEXT_PUBLIC_FIREBASE_API_KEY`
- `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`
- `NEXT_PUBLIC_FIREBASE_PROJECT_ID`
- `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET`
- `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`
- `NEXT_PUBLIC_FIREBASE_APP_ID`
- `NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID`

Firestoreの `vegetables` から商品を取得し、注文は `orders` に保存する実装です。開発時は本番の注文データに影響しない開発用プロジェクトを使い、Firestoreルールを別途設定してください。

レシピ生成API `/api/generate-recipe` はサーバー用の `GEMINI_API_KEY` を利用します。生成要求の内容をGeminiへ送信し、APIの契約・割当量によって料金や制限が生じます。キー設定なしでAIレシピ生成ができるわけではありません。

## 注文と決済の範囲

`app/checkout/[id]/page.tsx` で確認できる注文処理はFirestoreへの登録です。画面の支払方法の選択だけで、実際のオンライン決済・入金・配送が完了するものではありません。

## 主な構成

- `app/`: ページと画面ごとのスタイル
- `app/api/generate-recipe/route.ts`: Geminiによるレシピ生成
- `lib/firebase.ts`: Firebase初期化
- `lib/recipes.ts`: レシピ関連データ
- `public/`: 静的ファイル

環境設定や購入者の個人情報、実際の注文データをGitへ追加しないでください。
