# Day 3 午前：task-appと比較して言語化する（フロントエンジニアトラック）

> **対象：** フロントエンジニアトラック  
> **所要時間：** 約3時間  
> **前提：** Day 1・Day 2（FR）修了、task-spaの実装が完了していること

---

## このセッションで学ぶこと

- task-appとtask-spaの同じ機能が「なぜ違う書き方になるか」を説明できる
- SPAとNext.jsをいつ使い分けるかを自分の言葉で言える
- 2日間で学んだ技術の全体像を整理できる

---

## タイムライン

| 時間 | 内容 |
|---|---|
| 9:00〜10:30 | 1. task-appとtask-spaを比較する |
| 10:45〜11:45 | 2. 言語化ワーク |
| 11:45〜12:00 | 3. 振り返りとまとめ |

---

---

# 1. task-appとtask-spaを比較する

同じTODOアプリを2種類の構成で作りました。並べて比べることで、なぜ書き方が違うのかが見えてきます。

---

## データ取得の比較

**task-spaの場合（TanStack Query）：**

`task-spa/src/pages/TaskPage.tsx`

```typescript
const { data: tasks } = useQuery<Task[]>({
  queryKey: ['tasks'],
  queryFn: () => client.get('/api/tasks').then(res => res.data),
})
```

- ブラウザのJavaScriptがAPIを呼び出している
- データ取得中は `tasks` が `undefined` → ローディング状態の処理が必要
- Networkタブでリクエストが見える

---

**task-appの場合（Server Components / Server Actions）：**

`task-app/app/page.tsx` を開いて確認してください。

- **サーバーのコンポーネント自体**がDBに直接アクセスしている
- ブラウザからAPIを呼ぶ必要がない
- ローディング状態の管理が不要（サーバーが完成した画面を返す）

---

**比較：**

```
【task-spa：ブラウザがデータを取りに行く】

  ブラウザ
  └─ useQueryがAPIを呼ぶ
  └─ データが返ってくるまで待つ
  └─ データが来たら画面を更新する

【task-app：サーバーがデータを持って画面を作る】

  Next.jsサーバー
  └─ コンポーネントがDBに直接アクセス
  └─ データ取得済みのHTMLをブラウザに返す
```

```
考えてみよう：
task-spaでローディング中の表示を実装するには何が必要ですか？
（useQueryの返り値を調べてみてください）

______________________________
```

---

## 認証の比較

**task-spaの場合（手動JWT）：**

ログイン処理（`LoginPage.tsx`）：
```typescript
const res = await client.post('/api/auth/login', { email, password })
localStorage.setItem('token', res.data.token)
navigate('/tasks')
```

APIへの自動付与（`client.ts`）：
```typescript
client.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

---

**task-appの場合（NextAuth）：**

`task-app/app/auth.ts` を開いて確認してください。

```typescript
export const { handlers, auth, signIn, signOut } = NextAuth({
  session: { strategy: "jwt" },
  providers: [
    Credentials({
      async authorize(credentials) {
        // ユーザー検証ロジック
        return { id: String(user.id), email: user.email }
      },
    }),
  ],
})
```

NextAuthが自動でやってくれること：
- JWTの発行
- HttpOnly Cookieへの保存
- リクエストへの自動付与
- JWTの検証

---

**比較：**

| | task-spa | task-app |
|---|---|---|
| ログイン処理 | APIを自分で呼んでJWTを受け取る | `signIn()` を呼ぶだけ |
| JWTの保存場所 | localStorage（自分で保存） | HttpOnly Cookie（NextAuthが保存） |
| リクエストへの付与 | interceptorsで自動付与（自分で実装） | Cookieが自動送信される |
| JSからの読み取り | できる | できない（セキュリティ上安全） |

```
考えてみよう：
task-spaでlocalStorageを使い、task-appでHttpOnly Cookieを使う理由は何ですか？
どちらの方がセキュリティ上安全ですか？

______________________________
```

---

## フォームの比較

**task-spaの場合（useStateで管理）：**

```typescript
const [email, setEmail] = useState('')

<input
  value={email}
  onChange={e => setEmail(e.target.value)}
/>
```

**task-appの場合（React Hook Form）：**

`task-app/app/login/page.tsx` を開いて確認してください。

```typescript
const { register, handleSubmit } = useForm<FormData>()

<input {...register('email')} />
```

**比較：**

| | useStateで管理 | React Hook Form |
|---|---|---|
| 書き方 | inputごとにstateとonChangeが必要 | `register()` を渡すだけ |
| バリデーション | 自分で書く | 宣言的に書ける |
| 向いている場面 | シンプルなフォーム | 項目が多い・バリデーションが複雑なフォーム |

両方触れた今、どちらが良いというより「場面で使い分ける」が正解です。

---

## 2つのアーキテクチャの選び方

```
Next.js（task-app）を選ぶとき
├─ フロントとバックを同じチームが管理する
├─ SEO（検索エンジン）が重要なサービス
├─ ページの初期表示を速くしたい
└─ バックエンドエンジニアが少ない

SPA + API（task-spa + task-api）を選ぶとき
├─ フロントとバックを別チームで開発する
├─ 将来的にモバイルアプリも同じAPIを使う予定がある
├─ バックエンドが既存のAPIサーバーとして存在する
└─ フロントとバックを独立してリリースしたい
```

どちらが優れているわけではありません。プロジェクトの状況に応じて選びます。

---

---

# 2. 言語化ワーク

## ペア説明（30分）

2人1組になり、以下のテーマを交互に説明し合ってください。1人につき1〜2分。聞く側はメモを取り、分かりにくかった点を後でフィードバックします。

---

**テーマ1：SPAとは何か**

SPAを知らない人に説明するとしたら？

```
キーワード（使えると◎）：
Single Page Application / JavaScript / ブラウザ / 画面の書き換え
```

---

**テーマ2：JWTが必要な理由**

なぜAPIにアクセスするときにJWTが必要なのか？

```
キーワード（使えると◎）：
ステートレス / パスポート / 認証 / 毎回初めまして
```

---

**テーマ3：task-appとtask-spaの一番大きな違い**

同じTODOアプリなのに、なぜ書き方が変わるのか？

```
キーワード（使えると◎）：
SSR / SPA / 画面を作るのは誰か / APIサーバー
```

---

**フィードバックメモ欄：**

```
相手に説明してみて、うまく言えなかったところ：



相手から「分かりやすかった」と言われた部分：


```

---

## 一人まとめ（20分）

以下の問いに答えを書いてください。

```
Q1. 今回の研修で一番「なるほど」と思ったことは何ですか？




Q2. Day 2でtask-spaを実装して、一番難しかったところはどこですか？
    なぜ難しかったと思いますか？




Q3. 次に自分でWebアプリを作るとしたら、
    Next.jsとSPA+APIのどちらを選びますか？その理由は？



```

---

---

# 3. 振り返りとまとめ

## 2日間で作ったもの・学んだことの全体像

```
Day 1（共通）
├─ Webアプリの仕組み（ブラウザ・サーバー・DB・HTTP）
├─ task-appの観察（SSR）
├─ task-spa + task-apiの観察（SPA + WebAPI）
└─ JWT認証の仕組み

Day 2（FRトラック）
├─ Viteでプロジェクト作成
├─ APIクライアント（axios + interceptors）
├─ ルーティング（react-router-dom）
├─ ログイン機能（useStateでフォーム / localStorageにJWT保存）
├─ PrivateRoute（未ログイン時のアクセスガード）
└─ タスクCRUD（TanStack Query：useQuery・useMutation）

Day 3（FRトラック）
├─ task-appとの比較（データ取得・認証・フォーム）
└─ 2つのアーキテクチャの使い分け
```

---

## 今回使った技術スタック

```
フロントエンド（SPA）
├─ React          ← UIを作るライブラリ
├─ TypeScript     ← JavaScriptに型をつけたもの
├─ Vite           ← 開発サーバー・ビルドツール
├─ react-router-dom ← URLと画面の対応管理
├─ TanStack Query ← APIデータの取得・状態管理
└─ axios          ← HTTPクライアント

バックエンド（WebAPI）
├─ Spring Boot    ← REST APIサーバー
├─ Spring Security ← 認証・認可
├─ JPA            ← DBとのやりとり
├─ SQLite         ← データベース
└─ JWT（JJWT）    ← 認証トークン

フルスタック（参考：task-app）
├─ Next.js        ← フロント＋サーバーをまとめたフレームワーク
├─ NextAuth       ← 認証ライブラリ
├─ Prisma         ← DB操作
└─ React Hook Form ← フォーム管理
```

---

## 今後の学習ロードマップ

今回カバーできた範囲を土台に、次のステップへ進んでいきましょう。

```
今回カバーした内容
└─ React基礎・TypeScript・SPA構成・JWT認証・REST API連携

次のステップ
├─ エラーハンドリング（APIエラー時の画面表示）
├─ ローディング表示（useQueryのisPendingを活用）
├─ フォームバリデーション（React Hook Form + Zod）
├─ スタイリング（Tailwind CSSなど）
├─ テスト（Vitest / React Testing Library）
└─ デプロイ（Vercelなど）
```

---

## 自由メモ欄

```
2日間を通じて一番「なるほど」と思ったこと：




今後の実務で意識したいこと：




次に作ってみたいもの・試してみたいこと：


```
