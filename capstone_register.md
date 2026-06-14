# 総仕上げ：ユーザー登録機能を3つのアーキテクチャで実装する

> **対象：** フロントエンジニアトラック（Day 1〜3修了後）  
> **所要時間：** 目安なし（しっかり理解することが目標）  
> **前提：** task-api / task-spa / task-app / task-hybrid がすべて動作している状態

---

## このワークの目的

「タスク一覧を取得する」「タスクを追加する」という処理を、3つのアーキテクチャで実装してきました。  
このワークでは**ユーザー登録機能**という同じ機能を、アーキテクチャごとに実装します。

同じ機能でも実装の仕方がどう変わるかを比較することで、各アーキテクチャの特徴が定着します。

---

# Part 1：task-api にユーザー登録APIを追加する

## エンドポイントの設計

```
POST /api/auth/register

リクエスト:
{
  "email": "hanako@example.com",
  "password": "password123",
  "name": "Hanako"
}

レスポンス（成功）: 201 Created
レスポンス（重複）: 409 Conflict
```

## Q1. このエンドポイントをどのファイルに追加しますか？

```
答え：________________________________
理由：________________________________
```

<details>
<summary>確認する</summary>

`AuthController.java` に追加します。  
`/api/auth/login` と `/api/auth/register` はどちらも「認証フロー」に関する操作であり、  
「Userリソースの管理」ではないため、AuthController にまとめるのが自然です。

</details>

## Q2. RegisterRequest を作る

`LoginRequest.java` を参考に、`dto` パッケージに `RegisterRequest.java` を作ってください。

```java
// ここに書く
```

## Q3. register メソッドを実装する

`AuthController.java` に `register` メソッドを追加してください。  
やることを順番に整理してから書きましょう。

```
1. ________________________________
2. ________________________________
3. ________________________________
4. ________________________________
```

<details>
<summary>ヒント：重複チェックの書き方</summary>

```java
if (userRepository.findByEmail(request.email()).isPresent()) {
    return ResponseEntity.status(409).body(Map.of("error", "Email already in use"));
}
```

`Optional` の `.isPresent()` で「見つかったかどうか」を確認できます。  
`orElseThrow` の逆の使い方です。

</details>

<details>
<summary>ヒント：成功時のレスポンス</summary>

201 Created を返すには：

```java
return ResponseEntity.status(201).body(Map.of("message", "User registered successfully"));
```

</details>

## 動作確認

```bash
# 新規登録
curl -s -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"hanako@example.com","password":"password","name":"Hanako"}' | jq

# 重複登録（同じコマンドをもう一度）
curl -s -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"hanako@example.com","password":"password","name":"Hanako"}' | jq

# 登録したアカウントでログイン
curl -s -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"hanako@example.com","password":"password"}' | jq
```

```
確認ポイント：
□ 新規登録で 201 が返るか
□ 重複登録で 409 と "Email already in use" が返るか
□ 登録したアカウントでトークンが取得できるか
```

---

---

# Part 2：task-spa に登録フォームを追加する

## Q1. 何を作る必要があるか考えてください

```
1. ________________________________（画面）
2. ________________________________（ルーティング）
```

## Q2. RegisterPage.tsx を作る

`LoginPage.tsx` を参考に作ってください。違いは：
- フィールドが `email` / `password` / `name` の3つ
- 送信先は `POST /api/auth/register`
- 成功時は `/login` にリダイレクト
- 失敗時はエラーメッセージを表示する

**エラーメッセージを表示するために必要なものは何ですか？**

```
答え：________________________________
```

<details>
<summary>ヒント</summary>

エラーメッセージを「表示する」には、まず「保持する」必要があります。  
Reactでデータを保持するには `useState` を使います。

```typescript
const [error, setError] = useState('')
```

JSXで表示する：
```tsx
{error && <p>{error}</p>}
```

</details>

**axios でエラーを受け取るときの注意点：**

`try/catch` でエラーを受け取るとき、TypeScript は catch の変数を `unknown` 型として扱います。  
axios のエラーかどうかを安全に判定するには：

```typescript
import axios from 'axios'

} catch (e: unknown) {
  if (axios.isAxiosError(e)) {
    setError(e.response?.data?.error ?? '登録に失敗しました')
  } else {
    setError('登録に失敗しました')
  }
}
```

## Q3. App.tsx にルートを追加する

`/register` へのルートを追加してください。

## 動作確認

1. `http://localhost:5173/register` にアクセスして登録フォームが表示されるか
2. 新しいメールアドレスで登録できるか（→ `/login` にリダイレクトされるか）
3. 重複メールでエラーが表示されるか
4. 登録したアカウントでログインしてタスク操作ができるか

---

---

# Part 3：task-app に登録機能を追加する

task-app は Server Actions を使います。task-spa とは実装の仕方が大きく変わります。

## Q1. 何を作る必要があるか考えてください

```
1. ________________________________（画面）
2. ________________________________（Server Action）
```

## Q2. なぜ "use client" が必要かどうかで分かれるのか

| | task-app ログインページ | task-app 登録ページ |
|---|---|---|
| "use client" | 不要 | 必要 |
| 理由 | エラー時にリダイレクトするだけ | エラーをその場に表示する |

**ポイント：** 「サーバーの処理結果をその場でUIに反映する必要があるか」で判断します。

## Q3. app/register/actions.ts を作る

`"use server"` を宣言し、`createUser` 関数を実装してください。

やることを順番に整理してください：

```
1. Zodでバリデーション → 失敗なら_______を返す
2. DBで重複チェック → 重複があれば_______を返す
3. パスワードをハッシュ化（_______を使う）
4. prisma.user.create() で保存
5. 成功を返す
```

<details>
<summary>Zodのバリデーション例</summary>

```typescript
const UserSchema = z.object({
  email: z.email("メールアドレスの形式が正しくありません")
    .max(100, "100文字以内で入力してください"),
  password: z.string()
    .min(8, "8文字以上で入力してください")
    .max(20, "20文字以内で入力してください")
    .regex(/[a-z]/, "英小文字を1文字以上含めてください")
    .regex(/[A-Z]/, "英大文字を1文字以上含めてください")
    .regex(/[0-9]/, "数字を1文字以上含めてください"),
  name: z.string().min(1, "名前は必須です").max(20, "20文字以内で入力してください")
})
```

※ Zod v4 では `z.string().email()` は非推奨。`z.email()` を使います。

</details>

## Q4. app/register/page.tsx を作る

登録ページは Client Component（`"use client"`）です。  
`TaskForm.tsx` の `useTransition` パターンを参考にしてください。

```
必要なもの：
- useTransition（_______のため）
- useRouter（_______のため）
- useState（_______のため）
```

<details>
<summary>useTransition を使う理由</summary>

Server Action は非同期処理です。送信中にボタンを無効化したり、完了後に処理を行うために `useTransition` を使います。

```typescript
const [isPending, startTransition] = useTransition()

startTransition(async () => {
  const result = await createUser(null, formData)
  if (result.status === 'success') {
    router.push('/login')
  } else {
    setError(result.error)
  }
})
```

</details>

## Q5. proxy.ts の修正

`/register` ページにログインなしでアクセスできるようにしてください。

## 動作確認

1. `http://localhost:3000/register` にアクセス
2. 新規登録 → `/login` にリダイレクトされるか
3. 登録したアカウントでログインできるか
4. バリデーションエラー（パスワードが短い等）が表示されるか

---

---

# Part 4：task-hybrid に登録機能を追加する

task-hybrid は Route Handlers（API）と Client Component（画面）に分けて実装します。

## Q1. 何を作る必要があるか考えてください

```
1. ________________________________（APIエンドポイント）
2. ________________________________（登録画面）
```

## Q2. app/api/auth/register/route.ts を作る

task-api の `register` メソッドと同じ処理を Route Handler で実装します。

**fetch と axios のエラーハンドリングの違い：**

```
axios: 4xx/5xx のときに自動で例外を投げる → try/catch で受け取る

fetch: 4xx/5xx でも例外を投げない → res.ok でステータスを自分で確認する
```

Route Handler のレスポンスはすべて `NextResponse.json()` で返します：

```typescript
// 成功
return NextResponse.json({ message: 'ユーザー登録が完了しました' }, { status: 201 })

// バリデーションエラー
return NextResponse.json({ error: 'メッセージ' }, { status: 400 })

// 重複
return NextResponse.json({ error: 'そのメールアドレスはすでに使われています' }, { status: 409 })
```

## Q3. app/register/page.tsx を作る

task-hybrid のフロントは `fetch` を直接使います（TanStack Query は不要）。

**なぜ TanStack Query を使わないのか考えてみてください：**

```
答え：________________________________
```

<details>
<summary>確認する</summary>

TanStack Query のメリットはキャッシュと自動再取得です。登録は1回きりの操作でキャッシュも再取得も不要なため、`useState` + `fetch` で十分です。

</details>

## Q4. proxy.ts の修正

task-app と同様に `/register` を認証不要のページに追加してください。

## 動作確認

```bash
# APIを直接叩いてみる（Postmanでも可）
curl -s -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"jiro@example.com","password":"Password1","name":"Jiro"}' | jq
```

```
確認ポイント：
□ /api/auth/register に直接POSTできるか（task-appではできなかった）
□ ブラウザから登録できるか
□ 登録したアカウントでログインできるか
```

---

---

# 振り返り：4つのアーキテクチャの比較

## 同じ「ユーザー登録」がどう変わったか

| | task-api | task-spa | task-app | task-hybrid |
|---|---|---|---|---|
| APIの場所 | Spring Boot Controller | （なし・task-apiを使う） | Server Action | Route Handler |
| フロントの実装 | （なし） | useState + axios | useTransition + useActionState | useState + fetch |
| バリデーション | なし（今回） | Zodなし（axiosのエラーを受け取るだけ） | Zod（サーバー側） | Zod（Route Handler内） |
| エラーの受け取り方 | axios.isAxiosError | axios.isAxiosError | result.status で判定 | res.ok で判定 |
| 登録後のリダイレクト | （APIなので不要） | useNavigate('/login') | router.push('/login') | router.push('/login') |

## 考えてみよう

```
Q: task-app の登録APIをPostmanで叩くことはできますか？
   なぜできる/できないのですか？

答え：




Q: task-hybrid の登録APIはPostmanで叩けますか？
   task-app と何が違いますか？

答え：




Q: fetch と axios、どちらを使うか迷ったとき、
   あなたはどう判断しますか？

答え：



```

---

## 自由メモ欄

```
このワークで一番「なるほど」と思ったことは？




実装していて一番詰まったのはどのアーキテクチャのどの部分でしたか？




同じ機能を4つの方法で実装してみて、気づいたことは？



```
