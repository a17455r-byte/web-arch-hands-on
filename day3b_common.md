# Day 3 後半：実務で見るハイブリッド構成（共通）

> **対象：** QA・フロントエンジニア共通  
> **所要時間：** 約2時間  
> **前提：** Day 1〜3（各トラック）修了

---

## このセッションで学ぶこと

- 実務でよく見る「ハイブリッド構成」がどういうものか説明できる
- Next.jsの「Route Handlers」が何をするものか理解する
- Server ActionsとRoute Handlersをいつ使い分けるか判断できる
- task-hybridアプリの構成を図で説明できる

---

## なぜこのセッションが必要か

Day 1で見た2つのアプリは**スペクトラムの両端**でした。

```
← サーバーが多くの仕事をする              クライアントが多くの仕事をする →

  伝統的な       Next.js          Next.js +        純粋な
  SSR           Server Actions   Route Handlers    SPA + API
                     ↑          （内部WebAPI）         ↑
                 task-app             ↑           task-spa
                              ★実務でよく見る      + task-api
                               ハイブリッドゾーン
```

実務のアプリは「Next.js一択」でも「SPA+API一択」でもなく、**両方の要素を組み合わせた構成**になっていることが多くあります。

---

---

# 1. Route Handlersとは何か

## Next.jsの中にWebAPIを作る

Next.jsには**Route Handlers**という機能があります。これは「Next.jsプロジェクトの中にREST APIのエンドポイントを作る」仕組みです。

```
Next.jsプロジェクト（task-hybrid）
├── app/
│   ├── page.tsx          ← 通常の画面（Server/Client Component）
│   ├── login/
│   │   └── page.tsx      ← ログイン画面
│   └── api/              ← ここがRoute Handlers
│       └── tasks/
│           ├── route.ts  ← GET /api/tasks、POST /api/tasks
│           └── [id]/
│               └── route.ts  ← PUT /api/tasks/1、DELETE /api/tasks/1
```

`/api/tasks` にアクセスするとJSONが返ってきます。これはtask-apiのエンドポイントとまったく同じ使い方です。**ただし、別プロセスとして起動する必要がなく、Next.jsの中に同居しています。**

---

## Server ActionsとRoute Handlersの違い

同じNext.jsの機能ですが、役割が違います。

| | Server Actions | Route Handlers |
|---|---|---|
| 呼び出し方 | Reactコンポーネントから直接呼ぶ（RPC的） | URLへのHTTPリクエスト（REST的） |
| 外部からのアクセス | できない | できる（Postmanや他のアプリからも呼べる） |
| 向いている用途 | フォーム送信、UIから直接呼ぶ操作 | 外部公開が必要なAPI、モバイルと共有するAPI |
| task-appでの使用 | タスクの作成・削除など | 使っていない |
| task-hybridでの使用 | 使わない | タスクのCRUD全般 |

```
考えてみよう：
「将来モバイルアプリでも同じタスクデータを使いたい」
という要件がある場合、Server ActionsとRoute Handlers、
どちらが向いていますか？その理由は？

______________________________
```

---

# 2. task-hybridの構成

## 3つのアプリを並べて比較する

```
【task-app】
  ブラウザ → Next.jsサーバー（Server Actions + Server Components） → DB
  特徴：すべてサーバー処理。外からAPIは呼べない。


【task-spa + task-api】
  ブラウザ → task-spa（React SPA） → task-api（Spring Boot） → DB
  特徴：フロントとバックが完全に分離。別プロセスが2つ必要。


【task-hybrid】（新しく学ぶもの）
  ブラウザ → Next.js（画面） + Next.js（Route Handlers /api/...） → DB
  特徴：1つのNext.jsプロジェクトの中に画面とAPIが共存。
        APIは外部からも呼べる（Postmanで叩ける）。
        フロントはClient ComponentがAPIを直接呼ぶ（task-spaに似た動き）。
```

---

## task-hybridの技術スタック

| 要素 | 技術 | 役割 |
|---|---|---|
| フレームワーク | Next.js（App Router） | 画面とAPIの両方を担当 |
| 認証 | NextAuth（JWT） | task-appと同じ |
| データ取得（画面） | TanStack Query | Client ComponentがRoute Handlersを呼ぶ |
| API | Route Handlers | `/api/tasks` でJSON返却 |
| DB | Prisma + SQLite | task-appのPrismaと同じアプローチ |

---

## task-hybridの流れ

```
  ブラウザ（Client Component）         Next.jsサーバー              DB
         │                      ┌──────────────────┐              │
         │                      │  Route Handlers   │              │
         │──GET /api/tasks ───> │  /api/tasks/      │              │
         │                      │  route.ts         │──DB問い合わせ>│
         │                      │                   │<──データ ─── │
         │<──タスク一覧（JSON）── │                   │              │
         │                      │                   │              │
         │──POST /api/tasks ──> │                   │              │
         │                      │                   │──DB保存 ───> │
         │<──作成されたタスク ─── │                   │              │
         │                      └──────────────────┘              │
         │                                                         │
         │ ※認証はNextAuthがCookieで管理（task-appと同じ）
```

**task-spaと似ている点：**
- Client ComponentがHTTPリクエストでAPIを呼ぶ
- TanStack QueryでuseQuery / useMutationを使う
- NetworkタブにAPIリクエストが見える

**task-spaと違う点：**
- APIサーバーが別プロセスではなく、Next.jsの中に同居している
- 認証はNextAuthが管理（localStorageにJWTを自分で保存しない）
- プロジェクトが1つで完結する

---

# 3. QAの視点：何が変わるか

## テスト対象の比較

| | task-app | task-spa + task-api | task-hybrid |
|---|---|---|---|
| APIをPostmanで叩けるか | できない | できる（task-api） | **できる**（/api/...） |
| フロントと独立してAPIをテストできるか | できない | できる | **できる** |
| プロセスは何個か | 1つ | 2つ | 1つ |
| 認証トークンの場所 | HttpOnly Cookie | localStorage | HttpOnly Cookie |

**ポイント：** task-hybridは1プロジェクトで起動も1つですが、**APIはPostmanで独立してテストできます**。task-appではできなかったことが、Route Handlersを使うことでできるようになります。

---

## やってみよう：task-hybridのAPIをPostmanで叩く

task-hybridが起動している状態で試してください。

**まずログインしてJWTを取得する：**

```
POST http://localhost:3000/api/auth/login
Content-Type: application/json

{
  "email": "taro@example.com",
  "password": "password"
}
```

> task-hybridはNextAuthを使っているため、認証の仕組みがtask-apiと少し異なります。
> 実際のトークン取得方法はtask-hybridの実装に合わせて確認してください。

**タスク一覧を取得する：**

```
GET http://localhost:3000/api/tasks
Cookie: next-auth.session-token={token}
```

```
確認ポイント：
□ /api/tasks にGETリクエストを送るとJSONが返ってくるか
□ 認証なしで叩くと401が返ってくるか
□ task-apiのエンドポイントと使い方は似ているか？違いはあるか？

気づいたこと：
______________________________
```

---

# 4. FRの視点：何が変わるか

## コードの比較：データ取得

**task-spa（外部APIサーバーを呼ぶ）：**
```typescript
// baseURL: 'http://localhost:8080'（別プロセスのtask-api）
const { data: tasks } = useQuery({
  queryFn: () => client.get('/api/tasks').then(res => res.data),
})
```

**task-hybrid（Next.js内のRoute Handlersを呼ぶ）：**
```typescript
// 同じNext.jsプロジェクト内の /api/tasks を呼ぶ
const { data: tasks } = useQuery({
  queryFn: () => fetch('/api/tasks').then(res => res.json()),
})
```

書き方はほぼ同じです。違いは**呼び先が同じプロジェクト内かどうか**だけです。

---

## コードの比較：Route Handlersの中身

`app/api/tasks/route.ts` の例：

```typescript
import { NextResponse } from 'next/server'
import { auth } from '@/app/auth'
import { prisma } from '@/lib/prisma'

export async function GET() {
  const session = await auth()
  if (!session) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }

  const tasks = await prisma.task.findMany({
    where: { userId: Number(session.user.id) },
  })
  return NextResponse.json(tasks)
}
```

**Spring Bootの@RestControllerと対比すると：**

| Spring Boot | Next.js Route Handlers |
|---|---|
| `@GetMapping("/api/tasks")` | `export async function GET()` |
| `@PostMapping("/api/tasks")` | `export async function POST()` |
| `ResponseEntity<>` | `NextResponse.json(...)` |
| `@AuthenticationPrincipal` | `const session = await auth()` |

SpringBootでRESTコントローラーを書いたことがある方には馴染みやすい構造です。

```
考えてみよう：
task-appのServer Actionsと、task-hybridのRoute Handlersで、
同じ「タスク作成」処理を実装するとしたら、何が違いますか？

______________________________
```

---

# 5. 3つのアーキテクチャをまとめる

## どれを選ぶか

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Q: モバイルアプリやサードパーティが同じAPIを使う可能性がある？      │
│                                                                 │
│  YES → Route Handlers（task-hybrid）または SPA+API（task-spa）   │
│  NO  → Server Actions（task-app）でシンプルに                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Q: フロントとバックを完全に別チーム・別リポジトリで管理したい？     │
│                                                                 │
│  YES → SPA + API（task-spa + task-api）                         │
│  NO  → Next.js系（task-app または task-hybrid）                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Q: 一部の画面でリッチなクライアントサイドの動きが必要？            │
│  （リアルタイム更新、複雑なインタラクション等）                     │
│                                                                 │
│  YES → Client Component + Route Handlers（task-hybrid寄り）     │
│  NO  → Server Component + Server Actions（task-app寄り）        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**現実には、これらの判断が混在します。** 1つのプロジェクトの中で、シンプルな画面はServer Actionsで、外部公開が必要な機能はRoute Handlersで、というように使い分けるのが実務です。

---

## 自由メモ欄

```
今日学んだことで、一番「なるほど」と思ったことは何ですか？




「Server ActionsとRoute Handlers」の使い分けを、
明日から自分の言葉で説明するとしたら？



```
